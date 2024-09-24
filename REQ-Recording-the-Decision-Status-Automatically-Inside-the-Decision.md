RECORDING THE DECISION STATUS INSIDE THE DECISION

I've been doing this manually but its a lot of work. Is there a way we could do this automatically,

Basically what I am doing when I run the validator is to copy the summary into an expression box on the DRD so that you can:

  * quickly see the current status from the last time VV was run (you'd also see this summary if you export the model to a DMN file for use with Camunda or other tools
*  invoke the decision to get a summary of its status

Essentially you just add a box like this

![image](https://github.com/user-attachments/assets/e4ee46d9-fe3d-4196-a7dc-a3701b15af00)

that contains something like this (which comes directly from the Validator summary)

![image](https://github.com/user-attachments/assets/ae16dfc3-31a3-44d0-b015-4da9ab3a38e0)

When you execute the decision and specify the status table you'd get back something like this:


```
2024-09-24T23:07:22.177Z evaluating literal expression status eMAT06
2024-09-24T23:07:22.185Z { "status": { "syntax": "ok", "validation": "ok", "execution": "?", 
"date": "2024/09/24 22:56", "executable": "no", "complete": "no", "consistent": "no", 
"errors": 1, "warnings": 11, "info": 0, "actual rules": 5, "missing rules": 5, 
"test cases": 0, "unused inputs": 2, "unused outputs": 0, "gaps": 2, "redundant rules": 0 } }
```

Might also be convenient to add that information as an annotation like this so its immediately visible:

![image](https://github.com/user-attachments/assets/6a853841-3216-4af4-ae15-f06c1b1cba19)