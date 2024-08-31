# TABLES, EXPRESSIONS AND FUNCTIONS - DETERMINING DEPENDENCIES

## Tables: 
* Always modify state. i.e their actions change global variables within the decision 
* BVR might implement a pure functional table
* May have explicit or implicit input and output variables but they are always global within the decision 
* Dependencies can currently be determined by matching explicit input and output variable names.
* We currently don't have a way to determine dependencies using any implicit variable names in tables (though Marek can extract them from expressions)
* We may need to specify all the inputs to a table in an inputs[] array similar to what we do for a decision (particularly since in DMN tables can be decision in their own right)


## Expressions: 
* Always modify state - they read and write it
* Do not have explicit input variable names
* Any input variables will always be embedded in the expression. 
* We have to analyze the expression to determine the input variable names and then they can be made explicit
* Have exactly one explicit output variable name (and data type). This can be a basic data type or a structured object.
* Dependencies can be determined by matching input and output names one the input names are explicit

## Functions: 
* Should not modify state
* Inputs are always values, never variable names
* Outputs are always values, never variable names. 
* The function never sees the actual variable names, only their values.
* So dependencies involving functions can only be done using the function name, not the variable names
* Though setting a variable (modifying the state) may be done by the function caller eg total=function(A,B). Neve by the function itself.

We assume all function calls are purely functional in nature (eg Haskell-like):
1. can only use value passed in as arguments (independent of context)
2. cannot change any values outside the function (side effect free). 
3. Do not modify state