Rules, Tables, Decisions, Functions, Expressions (and even programs, excel sheets, sql queries, AI conversations) are all very different kinds of object but they have one thing in common:

The are all mappings from a collection of inputs to a collection of outputs. 

Some map from many inputs to many outputs (rules, tables, decisions)
Some map from many inputs to a single output (expressions and functions)

In this diagram the "mapping" might be an entire decision containing many different kinds of objects (tables, expressions, functions)

The inputs (A...G) might be plain data or they might be the output from some other mappings. Basically anytime an output from a mapping matches an input to another mapping you can connect them (lego-style) and assemble a mode complex mapping. And this concept works at any scale. From a single rule to a complex system as long as every kind of object conforms to the **inputs->mapping->outputs** structure.

![image](https://github.com/user-attachments/assets/85416c82-104e-46b6-8b85-459fa40aa785)

Looking inside the mapping we might see this detail (generic diagram):

![image](https://github.com/user-attachments/assets/0aafd5aa-b460-44c8-bf3d-45f4f12275d0)

Which would look like this in BVR when everything is modeled as a table. 
Currently we have to artificially enter the matching variable names or function names in order to make the diagram connect properly. This might be easier if each different kind of object is modeled differently.

![image](https://github.com/user-attachments/assets/89c08ed9-ad04-4bf4-bdc8-c4a6c3f502cb)





## Appendix Code to generate the graph
```
strict digraph U {rankdir="LR";size="30,30";
node [fontname = "Bitstream Vera Sans" fontsize = 12 shape = "record" ]; 
 edge [fontname = "Bitstream Vera Sans" fontsize = 12 ]; 

"T1" [shape=box,label="Table 1" color=black];
"T2" [shape=box,label="Table 2" color=black];
"T3" [shape=box,label="Table 3" color=black];

"E1" [shape=box,label="Expression 1" color=red];
"E2" [shape=box,label="Expression 2" color=red];

"F1" [shape=box,label="Function 1" color=green];
"F2" [shape=box,label="Function 2" color=green];

"A" [color=blue,shape=oval];
"B" [color=blue,shape=oval];
"C" [color=blue,shape=oval];
"D" [color=blue,shape=oval];
"E" [color=blue,shape=oval];
"F" [color=blue,shape=oval];
"G" [color=blue,shape=oval];
"output1" [color=blue,shape=oval];
"output2" [color=blue,shape=oval];

A->E1
B->E1
E1->F2
E2->F1
C->F2
D->F2
F2->T1
E->T1
F->T2
T1->T3
T2->T3
F1->T3
T3->output1
T1->output2
G->E2
A->E2
}
```