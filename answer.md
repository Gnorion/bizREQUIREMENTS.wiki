Part of the diagram shows this 

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/fbc36307-b411-48d3-b2f2-5fb8647e4a2a)

But what data is being produced by the lower table? The DRD does not tell you that. You have to open the table to find out.

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/f9214ae3-7fcc-4095-83e3-c035ff2fff3d)

It outputs an attribute named "customer risk category"

According to the DRD that attribute goes into the top table. But is that really what's happening?

You have to open the top table to see that it is expecting a variable named "customer risk"

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/819b3c57-19bf-4bf7-b3ab-42e6646d4d55)

But that does not come from the lower table. So where does it come from - you'd have to open every table to find out.
In fact it doesn't come from anywhere. So the decision can never work.

The problem here is that when you draw the DRD you are showing what you think will happen - not what is actually happening.

There really in no need to draw the DRD - if you have the tables then the DRD can be drawn automatically (and correctly)

## How Does BizVR Handle this?
In BizVR you do not draw the DRD - in fact you cannot draw it. It is created automatically based on the content of your tables. This means it will correctly display the dependencies between the tables if there are any.

Here's what BizVR would draw given the DMN above

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/82e9a62d-17ea-4abd-a926-f477cb2d9c6e)

You can immediately see that one of the tables is not connected to the others.

You can get more detail by running the validator which will tell you 
```
Attribute coverage risk category is set in a rule but is never used by other rules nor declared as a decision output
```

