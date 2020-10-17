```javascript
// Import files and invoke function per file
directory-import({ path: './routes', method: 'sync' }, (fileName, filePath, fileData) => {
  console.info({ fileName, filePath, fileData });
});
```