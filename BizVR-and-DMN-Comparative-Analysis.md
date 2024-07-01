# BizVR and DMN Comparative Analysis

The following table compares various Gnorion BVR features and functionalities with DMN standards. 
Moving forward, this analysis has to be broken down into respective functional/ business areas to provide a required level of granularity.

## General

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
|   Decision Validation and Verification| <b>yes</b> | no | native VV Engine that validates the Decision at any stage of the development  for more information refer <here>|
| ability to incorporate and execute external Decisions | <b>yes</b> | no | BVR decision can be defined externally and incorporated into BVR Decision just like Decision Table|

## Design/Model

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|

## Execution

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
| forward chaining | yes| yes| |
| backward chaining | yes| no| |
| pattern matching| yes| no| |
| performance| superior | low | BVR uses a sophisticated inference engine to execute rules in FC/BC/PM natively and compiles the resulting code to c language which is subsequently executed. This results in superior performance which cannot be matched by Java based inference engines especially when the rules are executed using BC inferencing strategy  |
| ability to execute rules in parallel| yes| no|  for complex Decisions (especially the ones that incorporate external Decisions)  BVR/VV  is able to decompose a Decision into parallel units and execute them in parallel using various affinity strategies |


## Instruction Set

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|
| FEEL support | yes| yes| |
| native ADT support| yes| no| more on that here ...|
| set comprehension support| yes| no| |
| list comprehension support | yes| no| |
| functional programming | yes| no| |
| categorical programming| yes| no|  in the future |
| native REST API support | yes| no| DMN does not provide any native support for the execution of REST API call from with a Decision Table |


## Business Decision Editor

introduction and description

| feature/capacity/functionality   | BVR  | DMN | notes |
| -------- | ------- | ---| --|

## Programming Paradigm 

Gnorion BR Decision have bee designed to provide a native programming apparatus for Application development in cloud based environments. While tradition Decision development has been focused on Decision modelling, Gnorion has developed a foundation to use the very same approach to develop business applications. The idea is to use Inference Engine to provide a foundation for application execution as opposed  to traditional imperative programming that is base on sequential instruction processing.

