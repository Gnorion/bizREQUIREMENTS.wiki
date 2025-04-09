# Subdecisons

Suppose you have some existing decisions named D1, D2 and D3. 
These will exist separately in the BVR environment and can be validated and tested separately.

Suppose you now wish to create a new decision named D0 that contains all of the decision tables in D1, D2 and D3.

if you simply copy all of the tables from D1,D2 and D3 into D0 then you just end up with a single decision that may be quite large.

What we need to be able to do is to include D1, D2 and D3 by reference so that no matter how many tables each of those decisions actually contains we only see three new boxes in D0 that indicate the included decisions.

When looking at D0 you would not see the rules contained in D1, D2, D3.

If you want see the actual rules for D1, say, you would just click on its box and the view would switch to that decision.


In order to add these subdecisions we will need a new menu item (eg "add Decision") that allows the user to navigate to and select the decision to be added

![image](https://github.com/user-attachments/assets/ed3ecf53-dea4-40f5-b957-82c5612a90a4)

NOTE: "add Decision Table" can be shortened to "Add Table"

The decision to be added must already exist.
When "download" is selected and the decision includes subdecisions we might ask the user if the subdecisions should be included in the download (or just the references to the subdecisions)

When looking at a decision that has been included in (one or more) other decisions we’d also need a way to see the including decisions since a change to a sub decision will affect all decision that include it.

This provides a way to reuse decisions.


# Behaviors

When a subdecision is included in another decision, all of the subdecisions inputs get added to the including decision.

The subdecision outputs are not automatically added since the including decision is probably going to reference those outputs in its own tables.  

Validator will automatically flag any variables that are unreferenced.

When running the validation check we will need the option to either include or exclude any or all of the subdecisions. Initially we make the assumption that the developer of D1, D2 and D3 has already done validation and testing. But eventually in the final stages of validation it will be necessary to include all the tables so validator can detect any conflicts between the decisions.

To do this the export json file just needs to have multiple decisions in the decisions array. The logic already exists to check across decisions.

We might need to flag the primary decision (eg MAIN = true) so VV knows which are subdecisions

We’ll need to give some thought on how to handle test cases. If you include all of the subdecisions the number could be huge.
I think VV can just work with the various values that are output from the subdecision rather than every possible combination of inputs.
Again we make an assumption that the subdecision has already been validated and tested.


I’ll add some actual examples here   [[REQ Sub Decision Example]]

# For discussion
when you download a decision that includes subdecisions, should they be included in the json export file? They probably need to be.

If they are not included and you import the model to a different user workspace you will not have all the rules.

If you want to validate a downloaded model that contains subdecisions, you will need all of them in order to correctly validate the model.

What happens when you import a model that contains subdecisions? if the references are to existing decisions then we need to be careful not to overwrite them (unless the user wants).
What if the subdecisions are in a different project, or different workspace?