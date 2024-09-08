## The Problem
Expression boxes have a completely different structure from tables.
Tables have rules, conditions, actions and condition parts and can have multiple inputs and outputs. 
Expressions are much simpler. They only have a single output variable and a single text expression. Expressions can have inputs but they are not explicit in DMN. BizVR can derive them using the parser and make them explicit in the BVR view (a big advantage)

So it's probably not going to work to try to force expressions into a table structure (which is what we are currently doing). 

We should handle this by creating a new kind of object specifically to model expressions though it can still appear on the diagram as a box.

![image](https://github.com/user-attachments/assets/055cccc8-cdc7-4320-937e-63ee89a863c2)
![image](https://github.com/user-attachments/assets/21279490-d5c1-4cce-a3f6-e902ecea110d)

## Solution: Model expressions as a different kind of object
This is what DMN does and it makes sense for us to do the same.

This could be represented in the export file by adding an expressions[] array and in BVR with a simplified editor window similar to DMN.
Since an expression still has inputs and outputs, we can use the same style box on the diagram to show explicitly what is going in and out and we can do dependency analysis on expressions and tables.

I think this is all we need in the export file - considerably simpler than the json for a table. We do need all of the elements from the DMN expression (including the text of the expression). VV won't do anything (currently) with that text but we need it to make sure the BVR file matches the DMN file.

![image](https://github.com/user-attachments/assets/8004c102-6d29-4d35-9c13-ddce4db70431)

This would be the better long term design.

Then we might also need to add DRG entries for "input-expression" and "expression-table" and "expression-expression" (not sure about that yet)

And eventually on the BVR side we might to represent expression boxes differently from tables - different color or different icon or different shape - or maybe its not important on the diagram to distinguish them. 