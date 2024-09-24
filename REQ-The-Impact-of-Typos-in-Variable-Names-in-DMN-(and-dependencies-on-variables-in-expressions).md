THE IMPACT OF SIMPLE TYPOS IN VARIABLE NAMES
Apparently a simple typo in the name of a variable is enough to stop execution and cause a "hang" eg triglyceride vs Triglyceride.
And of course since its not a syntax error DMN won't flag it
Fortunately VV warns when this happens - But we don't yet have all the messages in all the tabs so you may not see this message unless you look at the json results.
 
It also seems a lot safer to ignore labels entirely and only use names. Even if the label is spelled right, the name many not be - and you don't see the actual name if there's a label - you see the correctly spelled label and you think everything if fine but its not. 
 
Becomes a real pain to check every field.  The only time a textual label seems to make sense is when the underlying cell contains a complex expression. Then it only matters if the expression has its variables spelled correctly  - and there's no way to check that except by opening the cell and looking.
 
For example in this table average amount is NOT a variable (its just a label) so you cannot match it up with any output from another table

![image](https://github.com/user-attachments/assets/e988866c-ca3b-43aa-a86e-43dd1c598feb)

You actually have to look inside the cell to see what is really happening

![image](https://github.com/user-attachments/assets/e3caac65-74a4-4ba7-91a2-f9a8b9def0b1)

And that's where you discover that the real variables are amountA and amountb.
Those are the variables that need to be used for dependency analysis. And if either is misspelled then the execution hangs.
 
So in the BVR view we should not see average amount (since its not variable) but rather then TWO real variables amountA and amountb
 
The BVR view is much more helpful. You can actually see the expression and the variable names

![image](https://github.com/user-attachments/assets/f0461caf-96fa-4342-b2d2-c2481463d29f)

![image](https://github.com/user-attachments/assets/97c4ee67-fe2d-4d7a-bb48-363fb32cc76b)

 
However BVR does not yet detect the dependency between these two tables (using amountA)
 
If we put the variables explicitly in the table then the dependency will be shown:

![image](https://github.com/user-attachments/assets/acd42603-d31d-4d65-8288-b235edc07480)

The added variables don't actually need to be tested against anything:

![image](https://github.com/user-attachments/assets/97a26de5-d72a-443d-bf19-3e1f7fa4b981)

Representing it like this sort of makes sense since in reality amountA and amountb really are the inputs to the decision table. 

**mean(amountA,amountb)** is just a transient calculation

Although if there are some valid ranges for those variables then they could be added:

![image](https://github.com/user-attachments/assets/232359c3-16cf-43c7-b084-55b724db476c)
That also gives the option of taking action if either value is null to assign some default value.
Doing this would then enable the test case generator to have some idea of what values to use as test cases. Without that data it has no idea what values of the variables are possible.
has context menu

