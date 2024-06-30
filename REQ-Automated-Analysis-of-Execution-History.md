# REQ Automated Analysis of Execution History
* Lets assume we provide a mechanism for tracking the execution of every decision (name, start, stop, duration, inputs, outputs, how invoked, etc)
* Also provide a mechanism to analyze and aggregate these records to show overall performance of individual or groups of decisions.
* The results of this analysis would probably be displayed on the dashboard – but we might want to have a special decision service whose purpose is to monitor these statistics to identify possible problems.
* For example: gradually increasing execution  times, rules that don’t execute, rules that execute more than they should etc
