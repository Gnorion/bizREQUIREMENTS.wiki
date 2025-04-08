In this example we have a main decision that makes use of two subdecisions (D1 and D2)

![image](https://github.com/user-attachments/assets/4708e83b-10ea-48ff-a4a5-58f82ddff372)

The main decision is defined as follows

![image](https://github.com/user-attachments/assets/30909fcf-8643-4b9a-a712-b673c6db408b)

M1 is an actual decision table with rules:

![image](https://github.com/user-attachments/assets/6ce6d53b-2f0a-4c00-931d-caf5c2fd0834)

But D1 and D2 are just place holders that represent decisions (not tables) and serve to identify the inputs and outputs but not the logic.

You will see the actual logic when you click on D1 or D1 - the view will switch to that decision.

For example:

![image](https://github.com/user-attachments/assets/930c1422-cbaa-43a7-ba0a-a85de5d2adb9)

which has this decision table detail

![image](https://github.com/user-attachments/assets/4c3eca12-7ee6-4dd4-a9c0-1125ad1e6751)


NOTE: until BVR is updated to handle sub decisions, when you click on D1 or D2 you will be see a placeholder table like this which summarizes the sub decision inputs and outputs:

![image](https://github.com/user-attachments/assets/9e15e237-a004-4b3f-a2b7-aa2062121de2)

NOTE: since the main decision needs its own inputs AND all of the inputs to the subdecisions, the input box needs to look something like this:

![image](https://github.com/user-attachments/assets/a142b0a8-6536-4062-ad5e-478e690a5bbc)

Because M1 depends on D1 and D1 it requires ALL of the aggregated inputs.

