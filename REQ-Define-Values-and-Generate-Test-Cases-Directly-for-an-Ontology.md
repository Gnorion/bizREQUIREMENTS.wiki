
I already mapped out a technique for generating test cases that is independent of the actual rule model being tested (https://github.com/Gnorion/BizVR/wiki/Generic-Test-Case-Generation-From-DMN) 
And when you look at how it would get diagrammed in DMN it looks remarkably like an ontology.

We don't yet have an ontology in BVR , but it occurs to me that when we do it would be very easy to add in the capability to generate sample data directly from the ontology. All that would be needed is for the user to add sample values to each field in the ontology.
Here's the separate test data generator for the TLP example.

![image](https://github.com/user-attachments/assets/8a48ea6f-c827-41fa-8e0c-aa7ff9292227)

Each box on the diagram just needs to be populated with sample values and VV will automatically generate all the test cases.
For example this is all that's needed:

![image](https://github.com/user-attachments/assets/228c3fc4-dca1-4378-8f6b-913c0497b7c1)

And for the Hotel Benefits model:

![image](https://github.com/user-attachments/assets/54449594-71ab-4473-81d0-d90f74197476)


![image](https://github.com/user-attachments/assets/1141ec6d-ecd5-4227-85d1-688a933a06ad)
