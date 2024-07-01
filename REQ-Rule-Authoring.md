# REQ Rule Authoring
## General Description
Develop rule models using a top down approach that
1.	defines the rules at a high level using natural language (initially based on SBVR)
2.	does not require programming 
3.	can automatically generate required artifacts (data models executables)
“Natural Language definition of the decision as rules, decision tables, decision trees or flowcharts in a graphical editor without needing to learn a complex syntax. Productive in minutes, proficient in hours.”

## General Principle
* Should take a functional approach.
* Any place where a value is expected (in a rule, decision table function etc) we should be able to invoke ANY object that returns a value.
So, for example, a condition of a rule might have a reference to:
1.	A string that describes the condition to be tested (datatype inferred from the rule values)
2.	A named variable that is defined in the data model with a specific type
3.	A reference to a function that takes some input and returns a value
### Example
A business user should be able to enter individual rules in a variety of natural language forms such as
•	set status of Transaction to 'PUT-ON-HOLD' and flag of Transaction to 'POSSIBLE-FRAUD' if-and-only-if the amount of Transaction greater than 5000.
•	When amount of Transaction exceeds 5000 set status of Transaction to ‘HOLD’ and flag to ‘POSSIBLE-FRAUD’
•	if-and-only-if the amount of Transaction is over 5000 then set status of Transaction to 'PUT-ON-HOLD' and flag of Transaction to 'POSSIBLE-FRAUD'
•	if amount of Transaction > 5000 then set status of Transaction to 'HOLD' and flag of Transaction to 'POSSIBLE-FRAUD'

They should also be able to enter a group of related rules using a decision table format. And they should easily be able to switch between the representations

For the remainder of this document “Decision” represents any representation of single or multiple rules (decision tables, ifrules, ifmatch rules) that is capable of forward or backward chaining (execution sequence is determined dynamically at execution time. Anything else is just plain old coding (execution sequence must be predefined by the author at design time)

And BizVR should 
1.	check if it’s a valid rule and give guidance on correcting it
2.	check the rule for conflicts with other existing rules
3.	check the dependencies between this rule and others
4.	create the required data model to support the execution of the rule (when necessary)
5.	create a sufficient set of test data to support the testing of the rule
6.	create an executable microservice that can be executed or incorporated into other decisions

