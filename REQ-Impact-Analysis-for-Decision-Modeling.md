# REQ Impact Analysis Requirements for Decision Modeling
MeParish 9/28/2021, 11/15/2021 6/30/2024
1.	Find gaps or overlaps in the effective date ranges of a set of decision services (particularly the ones deployed in production)
2.	Find all versions of a decision service along with its effective date range
3.	Find which objects have changed from one version to another (If differences are detected then we can use the DIFF functionality to dig deeper and see exactly what changed)
4.	Find attributes/entities defined in the vocabulary that are not used in any rule
5.	Find all values/ranges against which a given attribute is tested in conditions [across all decision services that employ that vocab]
6.	Find all values that a given attribute is assigned as part of an action [across all decision services that employ that vocab]
7.	Find all disabled decision tables that are referred to in one or more ruleflows
8.	Find any decision tables that have no rules (but do have rule statements)
9.	Find any decision table that has a rule statement with no corresponding rule
10.	Find all test cases for a given ruleflow
11.	Find any ruleflow that does not have a test case
12.	Find all ruleflows that refer to a given decision table
13.	Find all decision tables that have unresolved ambiguities
14.	Find all decision tables that have missing rules
15.	Find all decision tables that are still flagged as invalid
16.	Find all test cases whose test values do not match up with the condition values tested in the decision tables
17.	Find all rules for which there is no test case
18.	Find all mutually exclusive decision tables (by virtue of their preconditions)
19.	Find all decision tables that a particular decision table X depends on (i.e the decision tables whose actions show up as conditions on decision table X – used recursively this could be the basis of a decision table dependency diagram)
20.	Find all the test cases that cause a particular rule to fire
21.	Find all decision tables that are not used in any ruleflow (maybe we forgot to connect it into a ruleflow)
22.	Find all decision tables that are used in more than one ruleflow (this is very important to know since a change to that decision table will affect all the flows where it is used)
23.	Find all the decision tables modified after a particular date or by a particular person
24.	Find all the decision tables/ruleflows that are currently deployed on a specified server
25.	Find any decision tables where there is a difference in the values or value ranges of the same attribute used in a condition
Ambiguity And Incompleteness
Currently we check for ambiguity across all the rules within a single decision table
The check is made to see if the same conditions can trigger two or more rules that will result in different actions. But there are other ambiguities that can arise (through simple mistakes on the part of the rule modeler) which I think we need to address 

Most potential customers ask about this during our standard skydiver demo
## 1. Ambiguity between rules on DIFFERENT decision tables
Example - we have 50 decision tables (one per state) with a preconditions that says App.state = 'CA' (etc)
Each decision table set the applicant's sales tax value.
Now if the user copies and pastes a decision table to create on for another state and forgets to change the precondition, but changes the sales tax rate, then we will have two rules for the same state and therefore a contradiction. Studio ought to warn the user of this possibility

## 2. Completeness Across Preconditions in Different Decision tables
There is also a problem with checking for completeness here too - if the possible values for state are the 50 states, but the user only creates sheets for 49 of them then we will have incompleteness - and in the current product no indication is given - in fact there is no easy way to determine if all 50 states have been covered except by opening each and every decision table (Imagine if we had a separate sheet for each of the 1500 ICD9 codes and we had missed some - it would be a much more difficult problem for the user to find any missing sheets)

And if we had 1500 decision tables, we would need to visit each sheet in order to check for ambiguity and incompleteness (that's a very tedious process - it sure would be nice if this could be done with a single button click.  It’s true that a modeler ought to do these checks at the time they create the sheet - but they might forget or we might have different person (a reviewer) who needs to check the rules for ambiguity and incompleteness.  (maybe a little flag on the tab to indicate that a sheet has unresolved ambiguity or incompleteness?)

## 3. Ambiguity within a single rule

Suppose there are two actions for the same rule.
The first action says tax = 10 and the second action says tax = 20 - clearly there is a contradiction (again because the user made a simple error) - but Studio will not find that problem.
## 4. Ambiguity within a single sheet (but caused by multiple instances)
Suppose the data model is Driver (with attribute risk) and Driver is associated with one or more vehicle (with attribute sportsCar).
We create a sheet that operates over the driver.vehicles with the following rules
•	if the vehicle is a sports car then the driver risk is high
•	if the vehicle is not a sports car then the driver risk is low
If we check this sheet for ambiguity then Studio will say it has no ambiguity.
But if we create test data with a driver with two vehicles one a sports car the other not a sports car then we may get the wrong answer.
This is because the contradiction is caused by two different vehicles passing through the same decision table at different times. For example if the sports car is processed last then the risk will be high but if the after the sports car is processed first then the risk will be low.
Again the problem lies with the way the user has modeled the rules - but Studio ought to alert the user to this potential problem.

## 5. Ambiguity Across Rulesets Decision Tables)

## 6. Ambiguity Across Decisions)

