|Use Case|Description|
|---|---|
|Current Expression|
|Previous Expression|
|Use of point| - Should only be used once between operators (inc. [^$]) <br /> - If left hanging should be closed with zero before execute or operator
|Use of left parenthesis| - If preceeded by a digit, should have a * appended first <br /> - Use should be counted, including use by a function
|Use of right parenthesis| - Should only be use if a number or expression occurs before closest LP <br /> - Should only be added if open parenthesis count > 0 <br /> - 0 and/or ')' should be added on execute if either/both conditions are violated on execute
|Use of execute| - If current statement begins with an operator, should be appended to previous statement  <br /> - Previous statement should default to 0, but not display as such <br /> - Current statement should default display 0, but be null <br /> - If current is null, should not execute
|Use of operators (+-/*%)|
|Use of digits|
|Use of functions|
|Use of negation|
|Use of clear all (C)|
|Use of clear expression (CE)|
|Use of backspace|