

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/1866c51e-7e27-4534-98eb-7408af0afb17)


![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/fa89dc54-9a30-49e6-b034-ba14315f3705)

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/bedb307c-9477-4951-a2bb-4498213d2450)

Note that the only implied order of execution is expressed by the hierarchical relationship eg ECGLVH must be done before Other and all the lower 7 decision tables must be executed before the Coronary Heart Disease decision table is executed.

This means that the engine is free to perform the execution of decision tables that are immediately subordinate to a decision table in any order it chooses 

In principle it could potentially execute them dynamically according to whether the rules in the higher decision table require the outputs from the lower sheet or not but because of the way the engine handles multiple objects (all objects are processed by each decision table in turn rather than a single object being processed by all decision table in turn) this may be impractical.

Also note that the male risk and female risk decision table are mutually exclusive (at least from the point of view of a single person) and so we really should have some means of indicating this. 

If the engine is told that two or more tables are mutually exclusive then this can help when checking for ambiguity across decision tables. Eg if there were 50 decision tables, one per state and they can be proved mutually exclusive (by examining their filters and preconditions) then their actions (as they relate to a single person) will not contain ambiguities. NOTE the meaning of mutually exclusive applies to the object that the decision tables are dealing with – and that context needs to be established.  If a common object is handled by two or more mutually exclusive decision tables then the potential for ambiguity still exists.

Example – Groups consist of Persons. Person.eligible may be determined in 50 different mutually exclusive decision tables (one per state). If the mutual exclusion is based on Person then we can guarantee no conflicts at the Person level. However if each of the 50 decision tables should set the Group.eligible attribute then we do have the potential for ambiguity (since the decision tables are not mutually exclusive with respect to the Group. As long as the setting of the Group.eligible attribute is outside the set of 50 decision tables (probably on a single sheet called “determine group eligiblility”) then we can also check the integrity easily. Of course this single sheet needs to come after all the others.

The generation of this decision table dependency diagram can be driven simply by selecting an attribute from the vocabulary.
In the diagram above selecting CVD Risk would generate the complete diagram above but selecting CHD risk would omit the CVD risk decision table
Visualizing the decision table dependency in this hierarchical fashion now permits an easy drill down mechanism. We could in fact show these dependencies in a more manageable way in the classical explorer style tree list (especially when there are a lot of decision tables):
