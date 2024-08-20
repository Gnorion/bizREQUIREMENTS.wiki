# Rule Development Methodology

## Rule Development Methodology	
1.	Identify the decision being made. This will be the outputs from the decision.	
2.	Identify the factors that affect the decision.	These will be the inputs to the decision.
3.	Identify the business objects, attributes and data types of these factors.
4.	List in English the rule statements that lead from the inputs to the outputs		
5.	Develop a vocabulary that defines the business objects, factors, attributes and types	
6.	Define the relationships between the various business objects (one to one, one to many etc)	
7.	Identify the structure of steps involved in making the decision	
8.	Group the rules into rule groups.	
9.	Enter all of the English rule statements that apply to each rule group.	
10.	Enter the natural language for each condition and action in the rule statement	
11.	Enter an expression that implements each of the natural language statements	
12.	Check the rules for ambiguity	
13.	Check the rules for completeness.	
14.	Create a test case for each rule group on its own.	
15.	Create a test case for every rule in your rule group.	
16.	Once rule groups are created and tested you can start assembling them into rule flows.	
17.	Create test cases for the entire rule flow.	

 

## 1.	Identify the decision being made.
For example “Determine the overall insurance risk for a property along with its annual premium”
At the very highest level this might be represented on a diagram with a single bubble (the DRD of DMN)
 
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/818708ab-2d16-4087-8f9d-a1b16783536e)

## 2.	Identify the factors that affect the decision. 
For example:
•	Insurance risk pricing tier is based on three factors: The customer risk, the property risk and the coverage risk.
•	Customer risk is based on customer bankruptcies, years at current address and years in business.
•	Property risk is based on type of construction, age, value and prior losses
•	Coverage risk is based on the type of peril and the coverage required

These factors might end up being sub-decisions or might all be in one place but initially we just need to be able to capture a simple list of all the rules that might affect the decision. Often these are already available in a word document.
## 3.	List in English the rule statements that make the decision 
Identify the data elements and their possible values. Maybe identify what are values and what are attributes..
### Property Risk Rules
* P10 Straw construction houses are always high risk because the wolf can easily blow them down
* P9 Stick construction houses 5 or more years old are high risk because the sticks get brittle
* P8 Stick construction houses under 5 years old are medium risk
* P7 Old (>15)  high value (>1000000)  Brick construction houses with high prior losses (>2000) are high risk
* P6 Old (>15) low value Brick construction houses with high prior losses are med risk
* P5 Medium age(>=5)  Brick construction houses with high prior losses are med risk
* P4 New Brick construction houses with high prior losses are low risk
* P3 Old High value Brick construction houses with low prior losses are med risk
* P2 Old low value Brick construction houses with low prior losses are low risk
* P1 Brick construction houses under 15 years old with low prior losses are low risk
### Customer Risk Rules
* C1 Customers with more than one bankruptcy are considered poor
* C2 Customers with one bankruptcy with less than 5 years in business and less than 5 years at the current addres are considered poor risk
* C3 Customers with one bankruptcy with less than 5 years at the current address are considered average
* C4 Customers with one bankruptcy with 5 or more years in business are considered average
* C5 Customers with no bankruptcies are considered excellent
### Coverage Risk Rules
* V1 Medical insurance for wolf attack is high risk; usually its the little pig that gets eaten
* V2 Content insurance for wolf attack is low risk; wolves rarely damage or steal the contents of the property
* V3 Content insurance is medium risk for the peril of wind;
* V4 Medical insurance for wind peril is medium

## 4.	Identify the business objects, attributes and data types of these factors.
The engine should be able to figure out the data types from the rule statements above
 
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/16eaa6c7-20df-455f-96fa-1e63f064481f)

 
## 5.	Develop a vocabulary that defines the business objects, factors, attributes and types
The formal data model or vocabulary will be very dependent on the tools being used

Customer has 
number of bankruptcies (which might be retrieved from a credit report), 
years in business and
 	years at current address (as reported on the application form)
Property has
has type of construction (Brick, Sticks, Straw), 
year of construction (from which age is determined), 
value (based on latest Zillow reports) and
 total amount of prior claimed losses (either reported by new customers or obtained from the database for existing customers)
Coverage has
Type of  peril (wolf attack, wind)
Type of coverage (medical, content)
## 6.	Define the relationships between the various business objects
Customers can have one or more properties. Properties can have one or more coverage. 
 
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/613fd223-24f9-4a22-8c2a-9bc48b6a3539)


If these already exist in a database (or other data source) you may be able to automatically generate the vocabulary

## 7.	Identify the structure of steps involved in making the decision
 In Corticon this will be defined in the ruleflow diagram:
 
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/e94f8b56-6c0f-4e84-94bf-570c1d1c79cb)

The problem with this is that the business person has to figure out the order of execution. With just four pieces it’s not too hard. But real systems have hundreds.
The rule engine should be able to figure out the order by simple backward chaining (see separate notes on “Arguments for a Decision Hierarchy Diagram”.
## 8.	Group the rules into rule groups. 
Typically all the rules that set the value of a given attribute will be in the same rule group. This is to ensure that you can do proper completeness and ambiguity checks. Sometimes the rules may be in multiple rule groups that are mutually exclusive. To ensure conflict free rules these should be set up in a branching rule flow.
## 9.	Enter all of the English rule statements that apply to each rule group. 
Initially these will be plain English statements. Later you may find it helpful to supplement these with actual values that occur during execution. If the source of the rules is actual code then you can also copy that into the rule statements as a reference.
Eg
* V1 Medical insurance for wolf attack is high risk; usually it’s the little pig that gets eaten
* V2 Content insurance for wolf attack is low risk; wolves rarely damage or steal the contents of the property
* V3 Content insurance is medium risk for the peril of wind; Wind rarely affects the fixtures and fittings
* V4 Medical insurance for wind peril is medium. Rarely get tornadoes.

## 10.	Enter the natural language for each condition and action in the rule statement 
You don’t need any special syntax here – the important thing is to capture the intent of the rule regardless of what data or attributes might later be used to implement it.
Eg
* How many bankruptcies does the customer have?
* How many years has the customer been at their current address?
* How many years has the customer been in business?
## 11.	Enter an expression that implements each of the natural language statements
This is where we have to look in the formal data model to find the specific class and attribute that holds the value we want to text BUT the business user should be able to complete the creation and testing of his rules WITHOUT typing them to a specific data model. For example do we know where bankruptcies will come from? Is it in our database? Or will we get it from a REST call to Experian. Maybe we haven’t decided.
## 12.	Check the rules for ambiguity
Fix any ambiguities by making the rules more specific. Avoid the temptation to use the override mechanism – it’s just too hard to see what’s happening if you do that. Corticon world you cannot do anything unless your model is  tied to a specific vocabulary. It should be possible to do some amount of validation of the rules BEFORE the vocabulary is fixed.
## 13.	Check the rules for completeness. 
Add any required missing rules. Even if you don’t care about those cases sometimes it’s helpful for the rules to explicitly say so just to avoid any misunderstanding. You may find that the completeness checker adds a lot of extra rules to deal with null values. You can either deal with them in the rule group if there aren’t too many. But a better approach is to create a validation rule group at the beginning of the decision that ensures that all required data is present. If it’s not then there’s no point in trying to execute the rest of the rules. If null is a valid value that the rules need to deal with then handle that in the rule group that deals with it.
Same here completeness should be verifiable even without a data model.
## 14.	Create a test case for each rule group on its own.
 If you make sure that each rule group is giving the proper results on its own you will have less headaches when you start putting them together in a ruleflow. 
Even testing should be possible without a data model.
For example if the user runs his rules and there are no implementations provided (i.e. no definition of where the data is coming from) then the rule engine should simply use the natural language expression to create a popup dialog box that asks the user to input a value. 
i.e.
```
TEST CASE 1
Inputs
How many bankruptcies does the customer have?			Ans: 2
How many years has the customer been at their current address?	Ans: 5
How many years has the customer been in business?			Ans: 4
Expected
Customer risk is	 High
Result
Customer risk is High – actual results agree with expected results
Because: Customers with more than one bankruptcy are considered high risk
```
This could be saved for subsequent runs.
## 15.	Create a test case for every rule in your rule group. 
That’s the only way you can be sure it’s fully tested. You can usually do this by entering multiple test entities in a single test tab. Sometime you need multiple tabs. For example to test the case where there is no input at all.
Since the engine knows all the rules in a particular group it can ensure the user provides test data to cover every possible rule.
## 16.	Once rule groups are created and tested you can start assembling them into rule flows. 
You could just string all the rule groups into one very long flow but in general it’s better to group related rule groups. You can do this in a single rule flow by using subflows or functions. Or if there are a lot of rule groups it can be more manageable to create separate ruleflows and then include them on the master flow that represents the decision service. You can always drill down from the top level ruleflow into the lower level ones.
It can be helpful to color code the various element of a ruleflow to aid in understanding
Again in Corticon the user has to decide on the order of execution. But the engine should do that.
## 17.	Create test cases for the entire rule flow. 
If you have already thoroughly tested the individual rule sheets this step should be fairly easy. At this point you are more concerned with the interaction of the rule sheets than their individual behavior.
If the ruleflow is particularly complex it can be helpful to develop additional rule groups whose purpose is to provide a cross check on the other rule groups. One example of this is a rulesheet that cross checks totals of records processed. Another example is rule groups that check to make sure that all rules have been tested by at least one test case.
