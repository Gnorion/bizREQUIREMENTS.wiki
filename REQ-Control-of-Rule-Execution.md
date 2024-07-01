# REQ for Control of Rule Execution
## At inferencing time (Rules about the Business)
## At posting time (Rules about the Rules)
* Aion currently allows the action of a rule to post another rule (or we can post rules under the control of a procedural if statement). 
* This mechanism allows us to control which rules are posted based on any arbitrary conditions we care to specify. 
* The problem is that these are essentially meta-rules and they are getting mixed up with the regular rules 
* (perhaps one could argue that they are still business rules no matter how abstract they may get). 
* (e.g. effective dates of rules or other conditions determining when a specific rule or arbitrary group of rules) should be posted to the inference engine.
* Perhaps in addition to the rule priority we should have a place to write rules that specify the conditions under which a rule may be posted - this could be kept very simple by providing a single Boolean attribute whose value is either supplied or inferenced for.
* (Didn't the old Aion DS have a mechanism like this? - or was that the entry conditions for a state).  The posting mechanism may become more critical as we externalize rules and have to make a conscious decision about which rules to load from a repository and post to the engine. It may be that the posting conditions are also used as retrieval criteria from the rule respository - much like the current query class mechanism - perhaps rules should follow this approach? Even to the extent of using the marker mechanism to dynamically control which sets of rules are retrieved.
* Rules in this category also need to be able to access the properties of rules and use them as conditions. Perhaps rules should just be instances of a rule class? Does it make sense that a business user might want to write a meta-rules like this: 
