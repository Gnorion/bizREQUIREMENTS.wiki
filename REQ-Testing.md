# REQ Testing
We need to find a way to provide testing at all levels of the development process.
 
Initially when a business user creates his very first decision table we need to be able to auto-generate a minimum set of test cases automatically so they can immediately execute that decision table and verify that it gives the results they expect. This would be the most fundamental level of unit testing. its part of the design process - not something you do later.
 
But as the user(s) begin to assemble more and more decision tables to build an overall decision we need ways to manage the testing.
 
For example - if a user has already "proved" that DT-1 and DT-2 separately produce the expected results then when we test DT-1 AND DT-2 as a combined unit of decision making do we really need to rerun all those individual decision table tests again. We shouldn't need to if we are smart.
 
However we do need to create test cases to cover the interaction between those two decision tables.
For example
Fred (who happens to work in Maine) creates  DT-1 which inputs length, width and height and outputs size {large, medium, small} - and Fred has test cases that prove that his decision table works properly (i.e. produces the results he expects)
Bill (who lives in Texas) creates DT-2 which inputs color, size and shape and outputs price. Bill also proves that his DT works correctly with a unit test.
 
However Bill in his DT tested size for {Large, Medium, Small} and even though his DT works properly from his point of view (and Fred's also works from his point of view), the combination of the two is doomed.
 
Our software needs to be able to catch this situation automatically as part of "integration" testing
 
In fact this is a very common kind of error in rule systems. Just a simple spelling error or misunderstanding of what values are to be tested can cause all kinds of issues.  Ideally we ought to catch this at design time rather than at testing time. Our system should know what Fred's DT outputs are and notice that Bill is not testing the same values. This needs to be done dynamically in real-time. (something that Excel spreadsheets cannot support - if Fred and Bill were using Excel to model their rules there would be no way to find the error until actual executable DTs are created and executed.)
A suitable warning (and suggestion how to fix it) could then be given.
 
Part of our testing tools should examine every possible value (discrete or range) to make sure that decision tables are not testing conditions that could never occur and that decision tables are creating values that do get consumed in later DTs. Or if they aren't at least give a warning.

