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
You need to put the word "condition" at the top of the first column where the conditions begin and the word "action" in the first column where the actions are specified. The word "annotations" will designate the end of the actions section
#### Row 2 
This should contains the labels for the conditions being tested in the rules. The labels may be anything including complex expressions
#### Row 3 onward
These rows should contain the conditions being tested (for condition columns) and the values to be set (for the actions).

The first blank row will signify the end of the rules.

### Defining Inputs and Outputs