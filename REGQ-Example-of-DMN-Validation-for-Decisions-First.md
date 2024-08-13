## Requirements to create DMN Validation example for Decisions First
1. When VV is called the export file needs to contain the declared decision inputs from the DMN XML file

![image](https://github.com/user-attachments/assets/d88c7eba-a20c-4526-9694-da8272484004)

They need to be in the json export file in the inputs array, the same way we already do for a BVR model.
Since the DMN model does not appears to specify the data type they can all be string (same as BVR)

2. The report tabs in BizVR need to be updated so we can see all of the report sections

3. We also need to be able to validate a single DMN table (the same way we do for a BVR model). Currently we can only validate DMN with the entire model.

4. We will also need to deploy the latest version of VV (which I am working on)

5. Once these changes are made, we will automatically get test cases for DMN

