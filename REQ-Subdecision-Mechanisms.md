# Subdecision Mechanisms
There are several ways that decisions can be structured.

The simplest is to have a single decision with all of its required tables defined within that decision.

However, if there are a lot of tables, the diagram can get cluttered and it can be hard to identify sub components of that decision (i.e. related sets of tables that perform some meaningful decision). You also cannot reuse any of the individual tables in other decisions. You can of course reuse the entire decision in other decisions.

So its useful to be able to define subdecisions (i.e. groupings of tables/rules)
## Method
* If the subdecision already exists then choose "**Add Existing Decision**" to include a reference to it in the main decision
* If the subdecision does not yet exist then choose "**Add New Decision**" include a reference to an empty decision (and fill in the details later)
* If you want to push set of tables into a subdecision then select them and choose "**Create Decision From Tables**". Choose where to save the new decision. The tables will be moved from the main decision to a separate decision and be replaced by a single subdecision box.
* If you want to pull a set of tables from a subdecision into the main decision then choose "**Add Tables from Decision**" and select the decision. Note: these will be copies of the original tables not references to them. The subdecision is not affect by this and will no longer affect the main decision.
* Click the subdecision box to open the separate decision in its own editor.
* Decisions can be included in many decisions.
* Any changes to the subdecision will affect every decision that includes it.

