# REQ Search BizVR Database
The BizVR database of rule models is already quite large.
Component|Count
-|-
Workspaces|40
Projects|240
Decisions|845
Tables|2943

So finding things can be a challenge. But we can start with a very basic search feature.

## Basic Search
* input:  search string with optional wild card symbols eg `*risk*`
* output: list of every asset that contains that string in any property grouped into Workspaces, Projects, Decisions, Rules, Conditions, Actions

## Category Search
* input:  search string with optional wild card symbols, choice of one or more category [Workspaces, Projects, Decisions, Rules, Conditions, Actions]
* output: list of every asset that contains that string in the selected properties grouped into the selected categories

## Tag Search
If we allow users to add optional tags to their models then we could provide a search based on the tag values. This would allow decision belong to more than one group (tag). Eg Healthcare, Manufacturing as business tags and consistency, completeness as validation tags. Excel, DMN and Excel as modeling tools tags etc 

The results from the search should be a list of links that you can click to see the actual asset that contains the string.