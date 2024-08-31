# TABLES, EXPRESSIONS AND FUNCTIONS - DETERMINING DEPENDENCIES

## Tables: 
Always modify state (unless we decide to implement a pure functional table)

May have explicit or implicit inputs and outputs. 

Explicit mean the actual name of the variable appears on its own as a condition or action and can be matched directly with other tables 

Implicit means the variable name is embedded within the condition or action and would need to be extracted in order to do matching

Dependencies can be determined by matching explicit input and output variable names.

We currently don't have a way to determine dependencies using any implicit variable names

## Expressions: 
Always modify state - they read and write it

Do not have explicit input variable names

Any input variables will always be embedded in the expression. 

We have to analyze the expression to determine the input variable names

Never have explicit inputs. 

Has exactly one explicit output variable name

Dependencies can be determined by matching input and output names

## Functions: 
Should not modify state

Inputs are always values, never variable names

Outputs are always values, never variable names. Though setting a variable may be done by the function caller eg total=function(A,B)

The function never sees the actual variable names, only their values.

So dependencies involving functions can only be done using the function name, not the variable names

Assuming function calls are purely functional in nature (eg Haskell):
1. can only use value passed in as arguments (independent of context)
2. cannot change any values outside the function (side effect free). i.e do not modify state