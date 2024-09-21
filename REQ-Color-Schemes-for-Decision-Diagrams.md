PROPOSAL TO ALLOW THE USER TO COLOR ELEMENTS OF THE DRD

* Is this feasible
* Should we do it

In a complex DRD like this, being able to control the manual layout helps a lot.

![image](https://github.com/user-attachments/assets/b9b1618a-9806-4b47-a46c-b1002d0528d6)

But we can probably improve it even more by allowing the user to color it to distinguish certain elements

For example we might need to distinguish the following

1 decision tables that contain the business rules 
![image](https://github.com/user-attachments/assets/d4f3c13f-8231-403a-89de-6f4ca4eda8bb)

2. Built in test cases 
![image](https://github.com/user-attachments/assets/60aa89e7-4083-40dc-ba61-fc27ca66897c)

3. Self Test Decision Tables
![image](https://github.com/user-attachments/assets/bebcbd36-dab4-4179-91d8-5f1b4e690bc1)

 
![image](https://github.com/user-attachments/assets/f5af745a-a51e-40ff-8966-8b27ac8de6a6)

 

This might also be a way to display search results when you have a large model - For example if you searched for any occurrence of "age" in your model it could color any table or expression box that refers to it (either as an input or output or both).   
 
This might also provide a way to show additional dependency information on top of the user's manual arrows. For example if the user selects a table we could highlight the actual set of tables that are needed if it is to execute (a sort of BC reference). 
 
Similarly you could select a table and show all the other tables that in some way depend on it - so you could do some impact analysis if you plan on changing that component (FC style)

When multiple rule authors are working on different parts of the same model you cold indicate areas of responsibility

![image](https://github.com/user-attachments/assets/0d74fefd-4b96-4c15-ae82-fe64d9980136)
