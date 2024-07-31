BVR has been designed with different objectives, mainly 
- provide much richer instruction set
- model at the higher abstraction level
- incorporate an intelligence to reason about BVR assets (decisions, table, sub-decisions, Ontologies and so on)
- alleviate the limits of Decision orientation and target much larger audience most notably programmers thus providing a powerful means for application development

The following table compares various Gnorion BVR features and functionalities with DMN standards. 
Moving forward, this analysis has to be broken down into respective functional/ business areas to provide a required level of granularity.

* [Decision Tables as the Universal Modeling Paradigm](https://github.com/Gnorion/BizVR/wiki/Decision-Tables-as-the-Universal-Modeling-Paradigm)
* [[Whats Wrong With DMN]]
* [Why is BizVR Different?](https://github.com/Gnorion/BizVR/wiki/Why-Is-BizVR-Different)
* [BizVR Methodology](https://github.com/Gnorion/BizVR/wiki/Methodology-for-Modeling-Decisions)
* [Self Assembly Workshop](https://github.com/Gnorion/BizVR/wiki/SELF-ASSEMBLY-OF-COMPONENTS)
* [A DMN BVR Validation Case Study](https://github.com/Gnorion/BizVR/wiki/A-DMN-BVR-Validation-Case-Study)
## General

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
|   Decision Validation and Verification| <b>yes</b> | no | native VV Engine that validates the Decision at any stage of the development.  more here [Rule Validation](https://github.com/Gnorion/BizVR/wiki/Rule-Validation)
| ability to incorporate and execute external Decisions | <b>yes</b> | no | BVR decision can be defined externally and incorporated into BVR Decision just like Decision Table|
| use of tables to model many concepts | <b>yes</b> | no | Besides decisions, BVR tables can model [ontologies](https://github.com/Gnorion/BizVR/wiki/Defining-Ontologies-Using-Decision-Tables), [constraints](https://github.com/Gnorion/BizVR/wiki/Defining-Constraints-in-Decision-Tables), and [many other kinds of object](https://github.com/Gnorion/BizVR/wiki/Different-Types-of-Decision-Tables)|

## Design/Model

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
Decision requirements diagram|automatic|manual|BizVR DRDs will always be in sync with the tables, DMN DRD may not [DRD](https://github.com/Gnorion/BizVR/wiki/Decision-Table-DRD-Views)
Decision Tables|Universal modeling|Only for rules|[Decision Tables](https://github.com/Gnorion/BizVR/wiki/Decision-Table-Syntax-and-Semantics)
Validation|built into the modeling  environment|No validation of the model|[Rule Validation](https://github.com/Gnorion/BizVR/wiki/Rule-Validation)
Ontology modeling and validation|yes|no|[Defining Ontologies Using Decision Tables](https://github.com/Gnorion/BizVR/wiki/Defining-Ontologies-Using-Decision-Tables)

## Execution

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
| forward chaining | yes| yes| [Inferencing](https://github.com/Gnorion/BizVR/wiki/Inferencing-with-Decision-Tables)|
| backward chaining | yes| no| |
| pattern matching| yes| no| [Pattern Matching](https://github.com/Gnorion/BizVR/wiki/Defining-Pattern-Matching-Logic-as-Decision-Tables)|
| performance| superior | low | BVR uses a sophisticated inference engine to execute rules in FC/BC/PM natively and compiles the resulting code to c language which is subsequently executed. This results in superior performance which cannot be matched by Java based inference engines especially when the rules are executed using BC inferencing strategy  |
| ability to execute rules in parallel| yes| no|  for complex Decisions (especially the ones that incorporate external Decisions)  BVR/VV  is able to decompose a Decision into parallel units and execute them in parallel using various affinity strategies [Parallel Execution](https://github.com/Gnorion/BizVR/wiki/Defining-Parallel-Execution-Using-Decision-Tables) |


## Instruction Set

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
| FEEL support | yes| yes|[BizVR to DMN expression mapping](https://github.com/Gnorion/BizVR/wiki/BizVR-to-DMN-FEEL-Expression-Mapping) |
| native ADT support| yes| no| more on that here ...|
| set comprehension support| yes| no|[Collections](https://github.com/Gnorion/BizVR/wiki/Processing-Collections-With-Decision-Tables) |
| list comprehension support | yes| no| lists are ordered collections [Lists](https://github.com/Gnorion/BizVR/wiki/BizVR-to-DMN-Collection-Mapping)|
| functional programming | yes| no| [Decision Tables as Functions](https://github.com/Gnorion/BizVR/wiki/Decision-Tables-as-Functions)|
| categorical programming| yes| no|  in the future [Categories](https://github.com/Gnorion/BizVR/wiki/Categories)|
| native REST API support | yes| no| DMN does not provide any native support for the execution of REST API call from with a Decision Table. [APIs](https://github.com/Gnorion/BizVR/wiki/Defining-API-Calls-Using-Decision-Tables) |


## Business Decision Editor

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|

## Programming Paradigm 

Gnorion BR Decision have bee designed to provide a native programming apparatus for Application development in cloud based environments. While tradition Decision development has been focused on Decision modelling, Gnorion has developed a foundation to use the very same approach to develop business applications. The idea is to use Inference Engine to provide a foundation for application execution as opposed  to traditional imperative programming that is base on sequential instruction processing.

