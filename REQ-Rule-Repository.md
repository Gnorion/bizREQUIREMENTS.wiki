# REQ for Rule Repository
## Store – put them away somewhere safe
* Query – find them again –	In various interesting ways
* Audit – see who messed with them
* Access – stop them messing with them
* Verify – see what I messed up
* Validate – see if I get the right answers
## Store, and retrieve at the individual rule level
(or any arbitrary grouping of rule defined by the user)
* I.e.rules may be grouped physically (as in Aion BRE) when they are part of a method (and hence cannot be posted separately) or they may be grouped logically 
* e.g (Tax Processing) a rule about social security number might be grouped both in the ssn rule group and in the header rule group. The header rule group might in turn be grouped into the Form group. Another very big group would be the group of all rules that are applicable to the 2001 tax year. Many of those rules would of course apply to all years.
* Rules should be retrievable and postable using any or all of these rule groups (with sufficient smarts to avoid posting duplicates). 
## Query the rules in arbitrary ways
* by name, by group, by condition, by action, by inference chain, by attribute, by author, by date modified, by rule type, 
* e.g. get me all the rules that contribute to adjusted gross income that were applicable to the 2002 tax year for form IT200.
* It should be possible to easily retrieve all the rules that affect a specified attribute (either directly as an action or indirectly as the result of an inference chain).  The repository should ensure that a consistent set of rules is returned as the result of a query (i.e. some kind of VALENS check needs to be performed on the resultant ruleset)
	 
## Trace the history of every rule
* who did what, when and why
* Give me a list of all the people who have modifed rule R1234 since last year together with details of what they modified and the reason for the modification. Show me five tax returns that were processed using this rule.
* Tell me the rules Joe updated recently. 
* Rerun any test cases associated with these rules and tell me if the results are different from the expected
## Control access to rules
* Who is allowed to read/write/execute a rule or rule group.
* Eg Can Joe access rule XXX. Give me a list of all the rules that Joe can access; 

## As a PM I'd like to know things like
* How many decisions still have unresolved issues (in each category of severity)
* List developers by number of errors
* List decision by number of missing rules
* Which decisions have not been tested yet
* What decisions are deployed
* How often have they been executed
* What's the average response time
.... and lots more... the list is endless
