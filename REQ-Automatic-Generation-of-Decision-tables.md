# REQ Automatic Generation of Decision Tables
* Given a decision table definition such as “Determine Price using Color, Size and Shape” we could, in principle, generate a template decision table for the user to fill in.
* If the vocabulary tells us that color is {red, green blue} and size is {large, medium, small} and shape is {round, square, oval} then there are 27 possible distinct combinations.
* Then we could generate DT with 27 rules for the user to add values for price.
* If the price was different for each of the 27 rules then its not possible to express the logic in fewer rules.
* However if there are fewer than 27 distinct prices then some degree of compression may be possible.
* For example if all red things are always  (regardless of size and shape) then we can eliminate the eight rules that deal with red and combinations of size and shape
