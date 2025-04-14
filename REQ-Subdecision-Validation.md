# Sub Decision Validation

The validator is designed to analyze a set of rules. It doesn't really care how those rules are organized into tables or decisions. It will simply analyze the set of rules that you send it.

So in order to analyze a decision that contains subdecisions it is necessary to put all the tables into the export file.

Validator already supports the ability to pass multiple decisions (in the "decisions" array)

In fact validator does not even care if these decisions are actually related - it will go ahead and check for completeness, consistency and redundancy.

In one special case - where you send exactly two decisions - VV will assume you want to compare them (in addition to all the other checks)

We'll need to consider whether we need additional VV rules that apply different checks when we know true subdecisions are involved - although the current VV will identify any dependencies between the decisions if they exist.