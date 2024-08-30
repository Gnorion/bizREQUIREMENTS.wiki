## The Problem
Since expression boxes have a completely different structure from tables it's probably not going to work to try to force them into a table structure (which is what we are currently doing). 

There are two ways we could handle this. Continue to represent expressions as tables, but mark them as "expressions" or alternatively create a new kind of object specifically to model expressions

## Model expressions as tables (rulesets) 
This is what we are currently doing. 
Any variables used inside the expression are represented as conditions in the table.
The table only has one (artificial) rule and only one action variable
We could flag such tables in the export file as expressions so VV can handle differently

![image](https://github.com/user-attachments/assets/bb7b3a3b-3512-4155-b7d5-53ec6124c608)

Standard tables would be of "type":"table"

This would provide a quick workaround without a lot of redesign (but should be considered temporary)

## Model expressions as a different kind of object
Create a new kind of object specifically to model expressions
This could be represented in the export file by adding an expressions[] array.

![image](https://github.com/user-attachments/assets/8004c102-6d29-4d35-9c13-ddce4db70431)

This would be the better long term design.

Then we might also need to add DRG entries for "input-expression" and "expression-table" and "expression-expression"

And eventually on the BVR side we might to represent expression boxes differently from tables.