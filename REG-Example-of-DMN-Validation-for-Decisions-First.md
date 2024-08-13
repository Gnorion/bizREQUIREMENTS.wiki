## Requirements to create DMN Validation example for Decisions First
1. When VV is called the export file needs to contain the declared decision inputs from the DMN XML file
```
  <inputData id="InputData_0wvtvfp" name="bankruptcies" />
  <inputData id="InputData_11xeves" name="years at current address" />
  <inputData id="InputData_094xj1t" name="years in business" />
  <inputData id="InputData_0g3z2wl" name="age" />
  <inputData id="InputData_16jepm3" name="value" />
  <inputData id="InputData_09vlxe8" name="construction" />
  <inputData id="InputData_14expd7" name="peril" />
  <inputData id="InputData_11g9haf" name="type" />
```
They need to be in the json export file in the inputs array, the same way we already do for a BVR model.
Since the DMN model does not appears to specify the data type they can all be string (same as BVR)
e.g. like this
```
"inputs" : [{"guid" : "InputData_14expd7","name" : "peril",             "type" : "string"}, 
            {"guid" : "InputData_094xj1t","name" : "years_in_business", "type" : "string"}
           ]
```
where the guid is taken from the DMN XML

Since DMN does not formally declare its outputs there's not much we can do there.

2. The report tabs in BizVR need to be updated so we can see all of the report sections

3. We also need to be able to validate a single DMN table (the same way we do for a BVR model). Currently we can only validate DMN with the entire model.

4. We will also need to deploy the latest version of VV (which I am working on)

5. Once these changes are made, we will automatically get test cases for DMN

