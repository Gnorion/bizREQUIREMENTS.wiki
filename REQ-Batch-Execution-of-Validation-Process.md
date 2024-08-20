### Essential Requirements
Should be able to choose a project or a workspace and the run the Validation engine on every decision in the selected item.
The batch process should produce a summary of the results in a tabular format similar to the current "SUMMARY" tab except with a column for each decision that was processed. This data can come directly from the summary section of the validator results json file.

### Example

![image](https://github.com/user-attachments/assets/9cc36c36-1217-4385-bfdd-c9986d45791b)

The results of the validation can then be examined by visiting each decision and looking at the tabs at the bottom of the screen for the details.


### Nice to Have Features
* If its feasible to hyperlink from the report summary directly to the affected decision that would be even better.
* And if we could search for all decisions that meet certain criteria and then apply the batch validation to that set that would be cool


* [[Batch Validation Sample js Code]]
* [[Batch Validation Comparison of Results (Regression Testing)]]
^ [[vv findAndCompare.js]]