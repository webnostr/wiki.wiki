## Example PUT / GET with auth


```JavaScript
const http = require('http');
const fs = require('fs');
const url = require('url');
const path = require('path');

const port = 3008;
const rootDir = 'data';

const isValidNostr = (nostr) => {
  return /^[0-9a-f]{32}$/.test(nostr);
};

const isValidTargetDir = (targetDir, nostr) => {
  const targetSegments = targetDir.split('/').filter(segment => segment !== '');
  return targetSegments.length === 1 && targetSegments[0] === nostr;
};

const getContentType = (ext) => {
  switch (ext) {
    case '.txt':
      return 'text/plain';
    case '.json':
      return 'application/json';
    default:
      return 'application/octet-stream';
  }
};

const server = http.createServer((req, res) => {
  const { method, url: reqUrl, headers } = req;
  const { pathname } = url.parse(reqUrl);
  const targetDir = path.dirname(pathname);

  if (method === 'PUT') {
    const nostr = headers.nostr;

    // Check for the "nostr" header and validate its format
    if (!nostr || !isValidNostr(nostr)) {
      res.statusCode = 401;
      res.end('Unauthorized: "nostr" header must be a 32 character lowercase hex string');
      return;
    }

    // Check if the target directory is valid
    if (!isValidTargetDir(targetDir, nostr)) {
      res.statusCode = 403;
      res.end('Forbidden: Target directory structure is invalid');
      return;
    }

    const targetPath = path.join('.', rootDir, pathname);

    // Ensure target directory exists
    fs.mkdir(path.dirname(targetPath), { recursive: true }, (err) => {
      if (err) {
        console.error(err);
        res.statusCode = 500;
        res.end('Error creating directory');
        return;
      }

      // Save the file
      const writeStream = fs.createWriteStream(targetPath);
      req.pipe(writeStream);
      writeStream.on('finish', () => {
        res.statusCode = 201;
        res.end('File created');
      });
      writeStream.on('error', (err) => {
        console.error(err);
        res.statusCode = 500;
        res.end('Error writing file');
      });
    });
  } else if (method === 'GET') {
    const targetPath = path.join('.', rootDir, pathname);

    // Read the file
    fs.readFile(targetPath, (err, data) => {
      if (err) {
        console.error(err);
        res.statusCode = 404;
        res.end('File not found');
      } else {
        const contentType = getContentType(path.extname(targetPath));
        res.setHeader('Content-Type', contentType);
        res.statusCode = 200;
        res.end(data);
      }
    });
  } else {
    res.statusCode = 405;
    res.end('Method not allowed');
  }
});

server.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});

```