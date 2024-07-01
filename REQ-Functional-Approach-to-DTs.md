# REQ Functional Approach to DTs
* Should we be considering a pure functional approach to decision tables. i.e. side effect free.
* In other words when a decision table is defined in terms of “Determine X using A, B, C” should X be the only allowable output?
* Maybe we have an option in our development environment:
> 1. Strictly enforce functional side effect free behavior
> 1. Allow side effects but warn user
> 1. Allow side effect with no warning

* If we strictly enforce the functional approach, EVERY input and output from a decision table would have to be formally defined in the interface. Any other variables used in the decision tables would be considered local.
* By allowing a DT to be embedded within the cell of another DT we effectively allow functional programming.
* For example in the RGB example 

![image](https://github.com/Gnorion/REQUIREMENTS/assets/116698180/8493a574-ee8b-4fee-a380-df129ddcd6ec)
