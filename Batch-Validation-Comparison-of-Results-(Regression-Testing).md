The batch validator saves the results to a file with the extension .vv

By changing this to .vv1, .vv2 etc you can keep a history of the changes in the validation report.

For example

![image](https://github.com/user-attachments/assets/39fb6863-93b3-4deb-9464-2bcf4df5e711)

You could also add the version number of the validator to the file name so you know which version produced which report.

![image](https://github.com/user-attachments/assets/ae3c90d1-410a-4da6-8b8c-25f682be694d)

## Manual DIFF between json Files
By using a json DIFF tool you csan see if there are any differences between the versions:

![image](https://github.com/user-attachments/assets/3d4fb8e4-2962-420f-93f9-c96a48e0b328)

## Individual Comparison of json Results Files
The comparison of versions of the results file can also be automated using this [[vv-compare.js]]

![image](https://github.com/user-attachments/assets/94dda285-7f36-4c50-99a1-146bb5d9e8a5)

## Batch Comparison of json Results Files
We can compare an entire batch of results file using this [[vv-findAndCompare.js]] to get a report like this
![image](https://github.com/user-attachments/assets/31d4b621-42df-437f-bc68-959898dd239e)



additional info from teams chat
MORE ON BATCH VALIDATION OF MULTIPLE DECISIONS
https://github.com/Gnorion/REQUIREMENTS/wiki/Batch-Validation-Comparison-of-Results-(Regression-Testing)
Currently this works with local copies of the export files that you have downloaded to your own computer.
At some point you will be able to run this directly against the decisions stored in BVR without having to download the export files.
In this case we will need to determine where all the results files will be saved? on the server or on the user's local file system?
Also currently when doing regression testing the comparison of versions of the results json files needs to be done manually. 
But eventually that too should be automated so that after running a large batch of validations you only see a short report of any variations
Actually we can automate the comparison of two versions of the validation report (or any pair of json files) using something like this https://github.com/Gnorion/REQUIREMENTS/wiki/vv-compare.js
It produces a default report like this currently by comparing every property in the json which means fields that would naturally be different will show as differences.
but we could customize it to just look at certain key fields - In fact we might define a decision table in BVR just for this purpose
