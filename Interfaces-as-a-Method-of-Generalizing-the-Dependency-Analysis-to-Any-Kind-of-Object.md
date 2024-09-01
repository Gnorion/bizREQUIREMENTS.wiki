see https://github.com/Gnorion/REQUIREMENTS/wiki/REQ-Generic-Mapping-Object-as-an-Interface-Definition for an introduction to the problem

In this diagram, 
* blue represents the variable names (which may be inputs to the entire decision, outputs from the entire decision or intermediate values passed between tables or expressions)
* red arrows represents dependencies between the mappings (tables, Expressions etc)
* black arrows represent dependencies between variable and tables or expressions
* there are four decision tables and one expression
* one variable (P) is not used
* one table (Determine R) produces no output and is not connected to the rest of the decision

![image](https://github.com/user-attachments/assets/8f0dddac-53db-4f88-8d51-d7713ceac039)

Even though the diagram contains a number of very different kinds of object (Tables, Expressions, Variables) a single generic dependency analysis algorithm was able to process all the objects. Not only that but its is able to process objects that have not yet even been defined.

How is this possible? Suppose we want to add in API calls, or java programs, or neural models and find dependencies between them. We don't know what these objects will look like, so how can we analyses them.

The trick to achieving this is something called "Interfaces"

We can write a totally generic algorithm that can find dependencies between ANY kind of object if we impose a few requirements on those objects.

In order to determine dependencies between any kinds of object we only need two things:
1. a list of the input variable names that its expecting
2. a list of the outputs variable names that it will create.

So whenever someone creates a new kind of object (for example a constraint solving component) they can create that object any way they want as long as they provide a means to see the inputs and the outputs

Simple Example

![image](https://github.com/user-attachments/assets/32d2ea3a-fcd2-4275-ad46-0a2e820fb9db)

![image](https://github.com/user-attachments/assets/7f140ae6-96f3-45f2-a5d4-83ceed0a1b7b)

