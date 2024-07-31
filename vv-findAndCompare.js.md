![image](https://github.com/user-attachments/assets/6275e8b7-908c-498e-b4f7-ee051daf6f39)
![image](https://github.com/user-attachments/assets/c726b2ce-eeb2-491f-897d-04b9d5816bb0)


# code for copying

```
const fs = require('fs');
const path = require('path');
const diff = require('deep-diff');
const directoryPath = 'J:\\Dropbox\\Logiki\\Backus\\DATA\\EMP Empty Cases\\' ; // Replace with your directory path

findAndComparePairs(directoryPath);

//FIND .VV AND .VV1 FILES IN A DIRECTORY AND MATCH BY BASE NAME
function findAndComparePairs(directoryPath) {
  console.log('Processing ' + directoryPath)
  const files = listFiles(directoryPath);
  // Create a map to find pairs of files with different extensions
  const filePairs = {};
  files.forEach(file => {
    const baseName = path.basename(file, path.extname(file));	// Get the base name without extension
    const extension = path.extname(file);
    if (extension === '.vv' || extension === '.vv1') {          // Check for .vv and .vv1 extensions
      if (!filePairs[baseName]) {filePairs[baseName] = {};}
      filePairs[baseName][extension] = file;
    }
  });
  Object.keys(filePairs).forEach(baseName => {                 // Apply compare function to each pair of files
    const pair = filePairs[baseName];
    if (pair['.vv'] && pair['.vv1']) {
      const file1 = path.join(directoryPath, pair['.vv']);
      const file2 = path.join(directoryPath, pair['.vv1']);
      compareJsonFiles(file1, file2);
    }
  });
}
//LIST FILES IN A DIRECTORY
function listFiles(directoryPath) {
  try {
    const files = fs.readdirSync(directoryPath);		// Read the contents of the directory
    const fileList = files.filter(file => fs.statSync(path.join(directoryPath, file)).isFile());  // Filter out only files (exclude directories)
    return fileList;} catch (error) {console.error("Error reading directory:", error);return [];
     }
}
// COMPARE TWO FILES
function compareJsonFiles(file1, file2)  {
  try {
    const json1 = readJsonFile(file1);
    const json2 = readJsonFile(file2);
    listDifferences(json1, json2, file1, file2);
      } catch (error) {console.error('Error reading or parsing files:', error);
  }
};
// LIST DIFFERENCES
function listDifferences(obj1, obj2, file1, file2) {   // Function to list differences between two JSON objects
  const differences = diff(obj1, obj2);
  console.log(`${file1}`);console.log(`${file2}`);
  if (differences) {
    differences.forEach((change) => {
      console.log(`Change type: ${change.kind}`);
      console.log(`Path: ${change.path.join(' -> ')}`);
      if (change.lhs !== undefined) console.log(`Old value: ${change.lhs}`);
      if (change.rhs !== undefined) console.log(`New value: ${change.rhs}`);
      console.log('---');
    });
  } else {
      console.log('No differences found.');
  }
};
// READ A JSON FILE AND PARSE IT
function readJsonFile(filePath) { return JSON.parse(fs.readFileSync(filePath, 'utf8'));}; // Function to read JSON file

```