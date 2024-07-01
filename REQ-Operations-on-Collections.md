# REQ Operations on Collections
More here: https://github.com/AionNext/BizCod/blob/main/Thoughts%20on%20Collections%20(MEP).md 
A collection can be sequenced on one or more attributes using ->sortedBy or ->sortedByDesc
Can return any data type including a collection
Query| Expressions
-|-
Is there any person over 65?			|{Person where age>65} ->notEmpty
Are there any persons between 13 and 19?	|	{Person where age in 13..19} ->notEmpty
Are there more than 2 persons between 20 and 65?|	{Person where age in 20..65}->size > 2
How many persons between 20 and 65?		|n={Person where age in 20..65}->size
Find males under 13				|{malesUnder13person in Person where age <13, gender='male'}
Are all the people over 65 male?		|	{Person where age>65}->forAll(gender='male')
Are there any males over 65 ?			|{Person where age>65,gender='male'}->notEmpty
Are there any non-males over 65?		|	{Person where age>65,gender<>'male'}->notEmpty
What is the highest income for males over 65? 	|highest={person.income whereage>65,gender='male'}->max
Is the youngest person over 65 a male?		|{Person.gender where age>65} ->sortedBy(age)->first = 'male'
What is the sum of incomes for people over 65	|incomeSum={Person.income where age>65}->sum
Is the lowest income for over 65s greater than zero?|	{Person.income where age>65} ->min >0

What is the average age of the oldest 3 males between 21 and 45? Returns a number. |avgAge={Person where age in 21..45, gender='male'} ->sortedBy(age)->first(3) ->avg

Which are the oldest 3 males between 21 and 45? Returns a collection of three Persons. |{oldest in Person where age in 21..45, gender='male'}->sortedBy(age)->first(3)
What is the sum of the incomes for the oldest N males? Returns a number|incomeSum={Person.income where gender='male'}->sortedByDesc(age)->first(N)->sum 
What state does the youngest person over 65 live in? returns one person.|state={Person.state where age>65}->sortedBy(age)->first
Find all the males over 65. Then find their average income.
{seniorMales in Person where gender=’male’,age>65}    | 	result is a collection named seniorMales saved for further use
seniorMaleAvgIncome={seniorMales.income}->avg	result is a value
Is the highest income of the youngest 5 males greater than 10000?|{person.income where gender='male'}	// returns a collection			
.|->sortedBy(age)			// sorts the collection on age
.|->first(5)				// gets the first five
.|->sortedByDesc(income)		// sorts them by descending income
.|->first > 10000			// checks if the highest income is greater than 10000

Is the person who has the lowest income over a threshold a particular gender
{Person.gender | income > threshold} ->sortedBy(income)->first = gender

Is there a male over 65?				{Person | age>65}->exists(gender='male')
{p in Person} ->exists(p.gender='male',p.age>65)

Find the sum of the two lowest book prices		lowest_two=
{Books}->sortedBy(price)->at(1).price + 
{Books}->sortedBy(price)->at(2).price

lowest_two=
{Books}->sortedBy(price)->first(2).price->sum

lowest_two=
{Books}->subSequence(1,2).price->sum

Find the set of pairs of persons			{p1 in Person, p2 in person where p1<>p2, p1.gender<>p2.gender}

Basic Collection Operators
size(), iterator(), add(), remove(), clear()
Single Collection operators
->next
->first(n)
->last(n)
->exists
->forall
->isEmpty
->notEmpty
->size
Multiple Collection operators (collections of same type)
->union					all = {males,females|union}
->intersection				common = {A,B|intersect}    
->difference				differences = {X,Y|difference}
Multiple Collection operators (collections of different type but implementing a common interface)
->merge					transportation = {cars, boats, planes | merge}
Attribute specific operators:
->max
->min
->avg
->allContain(<string>)
->uniqueCount(<string>)
Filters (produce subsets of a collection)
[list of any valid expression involving 
