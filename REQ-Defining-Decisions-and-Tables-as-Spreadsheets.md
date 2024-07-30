## Defining Decision Table Logic in Spreadsheet Format
Decision tables are basically grids that layout the rules in columns (or rows).

For example an excel spreadsheet like this can be imported into BVR

![image](https://github.com/user-attachments/assets/651e135b-c4c6-4347-a20b-dc420eb115bd)

And will display like this (you can toggle to the horizontal view if you prefer)

![image](https://github.com/user-attachments/assets/8a63e667-430e-4950-a09d-e7df58b04034)

### Formatting Requirements
There are very few restrictions on what you can put in the table.
#### Sheet Name
This will be used as the decision table name. It can be anything.
#### Row 1
The word "condition" should be at the top of the first column where the conditions begin and the word "action" should be in the first column where the actions are specified. The word "annotations" will designate the end of the actions section
#### Row 2 
This should contains the labels for the conditions being tested in the rules. The labels may be anything.
#### Row 3 onward
These rows should contain the conditions being tested (for condition columns) and the values to be set (for the actions).

Empty cells are used to indicate that particular condition is not relevant to the rule.

The first blank row will signify the end of the rules.

## Defining Inputs and Outputs
In order to generate a complete model BVR needs to know the set of inputs to the decision and the set of outputs from the decision.

These needs to be in separate tab named "Inputs-Outputs" like this:

![image](https://github.com/user-attachments/assets/c80d1586-58dc-4b07-8dc0-5b869a1a5e91)

The first column is the label for the condition being tested or the variable being set. Make sure you use the word "inputs" and "outputs" at the start of each section

The second column is the data type. You can use other columns for anything you like - they will not be imported (currently)

Make sure the labels you use on the Inputs-Outputs sheet match exactly the labels you use in your tables.

The validation process will check this for you but you can avoid a lot of error messages by checking this before you import.