# REQ BizVR Feature Gap Analysis
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/aea2316f-9fbd-438b-822e-c6c90ca68aac)
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/ac138cee-7add-4c06-b9e0-9168b1ea1ca8)
![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/2eda5215-d6c4-41fb-8051-8ae86df37286)

## Rule Editors
Type of Rule | Example
-|-
Rules about Data Elements |If age > 65 then risk = “high”
Rules about instances|If customer age > 65 and account balance > 5000
Multi instance “rules” – filtering|Seniors is all Customers where age >65
.|Similar to Select * from Customers where age >65
Rules about sets of instances (aliases)|Ifmatch seniors, accounts where …..
Rules about relationships between instances|If any Senior account includes “Bonds”
Rules about relationships |

## Data Definition
### Simple Data Elements
	Age is number greater than 0; 
	SSN is text length 9; 
	DOB is date(mm/dd/yy);
### Instance, Record, Row, Form
	every customer has age , ssn, dob
### Classes, Tables, Sets, Collections
	define senior as customer where customer age >65
	Instances should automatically join and leave defined collections whenever their membership criteria change
### Associations (Relationships among instances)
	every customer has 0..6 account
	Various implementations – list of pointer, instances of association class
