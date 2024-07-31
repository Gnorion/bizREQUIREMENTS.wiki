```
const fs 		= require('fs')
const axios 		= require('axios')    ;
const path 		= require('path');
const vvsUrl 		= 'http://137.220.51.183:7300/exec/vv'
const fileListPath 	= 'dir.txt'; 					// this file should contain the export file names to be processed

processFiles(fileListPath);						// start here

function processFiles(fileListPath) {					// Function to read a file containing the filenames of BVR export files
    fs.readFile(fileListPath, 'utf8',(err, data) => {			// data is the file content
       if (err) { console.error('Error reading the file list:', err); return; }		// error
       const fileNames = data.split(/\r?\n/).filter(Boolean);		// create a list of the filenames in the data
       fileNames.forEach((fileName, index) => {				// for each file name
           var filePath = path.resolve(fileName);      			// resolve path;	   
		   exec_vv_engine(filePath) });				// call the validation engine with the filename to be processed
       });
	 //  console.log('Total files processed: ' + fileNames.length); // Display count after all files are processed
   }

function exec_vv_engine(filePath) {					// validate a single export file
    let oneFile = filePath						// the full path to the export file
	fs.readFile(oneFile, 'utf8', (err, fileContent) => {		// fileContent is the json content of the file
		if (err) {console.error(`Error reading file ${oneFile}:`, err);return;}
		let content = JSON.parse(fileContent)			// content is the parsed form of fileContent
		let dec = content.space.projects[0].decisions[0]	// dec is the decision component
		console.log('rexi-space | [exec_vv_engine] started} ' + oneFile );			// message to console
		var start = new Date().getTime();
		let data = { id: 'decision x', rules: dec.rulesets, input: dec.rulesets }   //console.log(data)
		axios.post(vvsUrl, data)
        .then(function (response) {					// handle response from vv
            var end = new Date().getTime();
            console.log(`duration (ms) ${end - start}`)			//console.log(response.data)
			var outputFile=oneFile + ".vv"			// append .vv for theoutput file name
            fs.writeFileSync(outputFile, JSON.stringify(response.data));// write the output
            //console.log('rexi-space | [exec_vv_engine] completed }');	// log completion
        })
        .catch(function (error) {console.log(error, oneFile);})
    })
}

```