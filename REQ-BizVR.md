# BizVR Requirements
1. How useful to customers - would they pay for it 
2. How broad an audience for the feature 
3. How difficult to implement 
4. How unique is the feature - do others also have it?
5. How cool is the feature. The wow factor. 
6. Is the feature a “must have”? This would probably have a higher weighting than the others. Eg decision tables is an absolute must have. But DMN style tables would just be desirable. 

Maybe we write rules to assign a priority score?
Maybe a 1..10 score for each item.
Then we add the scores.
Requirements with a 60 get done before those with a 10?

See also Feature Matrix.xslx

* •	Automatic import from DMN, Excel, word, other rule engines, other programming languages 
* •	Automatic discovery of rule logic from data (machine learning, neural networks, iterative dichotomizer)
* •	Automatic generation of audit trails (how did we make all these decisions) (rule changes and decision execution)
* •	Automatic export to various platforms (Linux, windows, mac, iOS other)
* •	Automatic generation of documentation (word, excel, html etc)  
* •	Automatic generation of decision views (by condition, by action) [see document on decision views]
* •	Automatic generation of the data model (ontologies, UML, RDF) Connection to process/control logic artifacts too (not just decisioning components) Dave
* •	Automatic connection to data sources (just get me my data) (relational databases, graphical databases, Excel and other)
* •	Automatic generation of decision tables (here are my rules – convert to a DT) from rules & the reverse Is this DMN rules?(Dave) yes
* •	Automatic generation of test cases and regression tests (Analyse the rules – generate test cases)  See Dave’s PPT and paper
* •	Automatic deployment of the decision to the server environment (as micro services)  Create a dashboard for RES (Rule Execution Server).  Create standalone RES environment (Dave)
* •	Automatic generation of client applications that can invoke the decision good idea, jumpstart the calling of decision (Unit test related), in python? (Dave)
* •	Automatic monitoring of executing decisions  (what’s happening right now)
* •	Automatic analysis of execution history (historically which rules fired, which didn’t, statistical analysis) Optimization, Champion/Challenger capability.  Used/Used-by? (Dave)
* •	Automatic reconfiguration for performance (both rules and server)
* •	Automatic Visual Decision Execution (graphical testing.debugging)
* •	Automatic Impact Analysis for Decision Modeling (what’s affected if I change this)
* •	Decision Hierarchy Diagram & Impact Analysis (how does everything relate)
* •	Automatic Generation of Documentation (create  pdf that describes it all)
* •	Control of Rule Execution (I want to change the behavior in real time)
* •	Decision Analysis  What does this mean?
* •	Decision Verification (checking for consistency and completeness)
* •	Global Decision Table (Marek?) Possible implementation idea (tool?)
* •	Operations on Collections (I want an easy way to refer to subsets of data)
* •	Reverse Engineering Apps (Aion or Corticon) to Generate DMN or Other Artifacts
* •	Rule Authoring (its got to be powerful yet easy)
* •	Rule Repository (where does it all get stored)  How represented?  Textual flat file (like Aion?)
* •	Rule Versioning (who changed what,when and why)
* •	Standard Design Pattern Templates  (I don’t have time to start from scratch)
* •	Synchronous Decision Table Cell   (?)
* •	Validation  (Testing)
* •	Web Based Rule Editor  (what will it look like)
* •	Workflow? RuleFlow?
* •	Automatic configuration of the server Default Server configuration?
* •	Automatic generation and graphical depiction of the execution flow by examining the dependencies
* •	Administrator console for the Rule Execution Server including deployment macro’s (Test, SIT, UAT, PROD)
* •	Governance model for rule development & initial deployment (Test)
* •	Governance model for Release Management, including common repositories (GitHub, etc)
* •	Global possible value analysis (what are all the possible values (or ranges) of the attribute insurance_risk throughout my entire system – are there any discrepancies in where the values and set and where the values are tested – for example DT-37 tests for risk = “super high” but no other DT sets that value – so that rule will never fire)
* •	Rule coverage analysis (part of testing or even in production). Are there any rules that never fire? Which rules fire the most?


All of the automatic features would be customizable (default mode, wizard mode, expert mode)

Miscellaneous Ideas
* NEW PRODUCT
* .. New Metaphor
* .. .. Decision Tree
* .. .. Natural Language
* .. .. Guided IF/THEN (like Ilog and others)
* .. New UI Framework
* .. .. Web-based
* .. New Metaphor and UI
* .. .. MS Word
* .. New Decision Type
* .. .. Predictive (analytics)
* .. .. Optimization
* .. .. Complex Event Processing
* .. Model Analysis (logical analysis of design)
* .. Rule Harvesting
* .. Translation/Import from competitor's model
* .. Export to alternate engines
* .. BI framework for rule-driven analysis
* .. BAM for Decisions
* .. Analysis and Reporting 
* .. .. Design
* .. .. Execution
* .. Server Management and Administration
* .. Repository




ENHANCEMENTS
* .. Analysis
* .. .. Ambiguity check across rulesheets
* .. Import of various data models
* .. Auto generation of web forms (for testing)
* .. Auto generation of test data
* .. Auto generation of web forms to manipulate parameterized values
* .. Reporting
* .. .. Natural language representation or at least rule statements only
* .. Metadata
* .. .. Self-documenting rules
* .. Natural Language View
* .. Extended Operator Support for Complex Data

Vocab import directly from database schema
variable font size

Miscellaneous Items (may be duplicates)
* Ideas
* Core Rule Modeling
* 	Rule Modeling Quality
* 		Ambiguity
* 			across rulesheets
* 			across rulesets
* 			
* 		Completeness
* 	Rule Modeling metaphors
* 		Vocabulary diagrams (fact models)
* 		If then rules
* 		Decision trees
* 	Rule Modeling Automation
* 		Automatic generation of rules (using KXEN)
* 	 	Automatic refactoring	
* 		Automatic Test Case generation
* 		Automatic Generation of Vocab
* 			From UML
* 			Database Schema
* 			XSD
* 			.Net objects
* 			Java objects
* 			Other sources
* 	Rule Model Meta Data
* Introspection
* 	Export to database from Studio
* 		ie export the rule components to separate tables
* 	Import from various sources
* 		generate a rule model from the exported table representation
*         Interim - we can do something with Composite to show the capability but it needs to be more automatic
* Integration
* 	Being Invoked
* 	Invoking
* 		Web services
* Execution
* 	Web Console
* 	Batch mode
* 	Auto GUI generation

* Management
* 	Coordination of multiple authors
* 	Logging of rule editing actions	
* Debugging
* 	Graphical debugging of locally or remotely executed rules
* 	Breakpoints in flow rules and decision tables
* 	Display of current data during rule execution
* 	Rule execution timings

* Auto populate the database connection information from a predefined list of templates
* 	hsql, sql, teradata, composite, postgres, oracle etc
* Inferencing deficiencies
* Rule sheet English
* Rulesheet refactoring
* Rule statement traceability
* Rule impact analysis
* Ruleset metadata
* Rule Coverage analysis
* Rule Wizards
* Rulesheet template generator
* Rulesheets as Internal Functions
* Debugging
* Rule decomposition

* Extended operators in .NET
* Report output from Studio?


1. Rule statement summary sheet (potential for partnering with RuleARTS?)
2. Automatic vocabulary refactoring to produce the minimum vocab for a set of decision services that use the same vocab
3. Jan Van Nim's Decision Service Analyser (hyperlinked cross references within and across decision services - see BRF Doc index.html for an example)
4. Decision Service Review (joe Harges) + 
5. identification of ambiguity across instances (i.e setting attributes at the wrong scope level)
6. Contradiction in actions for a single rule
7. Contradiction across rulesheets
8. Pattern matching - dynamic response to new or changed instances.
9. Impact analysis - backward - to all things that affect a given attribute (i.e that it depends on) and forward to all things that are affected by an attribute (i.e that depend on it)
10. Value analysis - summary report of all the value ranges within and across rulesheets of the value ranges and attribute is tested for
11. Automatic refactoring of sets of rulesheets - either combining or separating where appropriate
12. ability to export a vocab as a Visio diagram (or Rose Model)


