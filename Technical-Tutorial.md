The past two, almost three, weeks that I have studied at The Iron Yard have given me an extremely large set of tools, and almost daily code revelations.  The one that stood out the most to me was how to write, and the function of, the for loop.

The for loop is used for iteration, and its uses are almost limitless.  The basic syntax to a for loop looks similar to this:
for(var counting_variable = [value]; counting_variable [Comparison Modifier] comparison_value; counting_variable[modifier]){} 

var: Declares a variable.
counting_variable: anything you choose that is not reserved by JavaScript meant to emulate a counter.
value: a number that declares the starting value of your counter.
Comparison Modifier: A comparison or equality modifier ex[ >, <, ==, === ]
comparison_value: The end point of your counter.
modifier: How much you want your counter to count by. ++ is a standard modifier and means +1 per iteration.

or 

for(var i = 0; i < 100; i++){}.
  
The first example replaces the values with words that describe the value, whereas the second example is how the loop would look in actual code.

In the second example, the loop will repeat until the counting variable i is just less than 100 and will add one to itself every iteration of the loop.
  