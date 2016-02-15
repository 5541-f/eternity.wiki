|Use Case|Description|
|---|---|
|Current Expression| - Displays/set to empty by default
|Previous Expression| - Displays empty by default and set to empty
|Use of point| - Should only be used once between operators (inc. [^$]) <br /> - If left hanging should be closed with zero before execute or operator
|Use of left parenthesis| - If preceeded by a digit, should have a * appended first <br /> - Use should be counted, including use by a function
|Use of right parenthesis| - Should only be use if a number or expression occurs before closest LP <br /> - Should only be added if open parenthesis count > 0 <br /> - 0 and/or ')' should be added on execute if either/both conditions are violated on execute
|Use of execute| - If current statement begins with an operator, should be appended to previous statement  <br /> - Previous statement should default to 0, but not display as such <br /> - Current statement should default display 0, but be null <br /> - If current is null, should not execute <br /> - Executed statement is displayed/set to previous <br /> - Result is displayed/set to current
|Use of operators (+-/*%)| - Must be preceded by ^ or digit <br /> - Identity (0 or 1) added if left open
|Use of digits| - Digits can be added at any time
|Use of functions| - Functions can be added anywhere <br /> - Functions take a take a single argument <br /> - Follow parenthesis open, close, and default (0) rules
|Use of negation| - Negation applies to nearest set of digits <br /> - Can be reversed
|Use of clear all (C)| - Previous and current are set to empty <br /> - Previous displays nothing and Current displays 0
|Use of clear expression (CE)| - Current is set to empty and displays 0
|Use of backspace| - Erase current expression 1 character at a time
|Errors| - Display ERROR in current and description in previous, reset both empty

Pre	- Default set to empty
	- Default displays empty
Cur	- Default set to empty
	- Default displays 0
(	- can only be added after an operator, '(' or '^'
	- increments parentheses depth count
	- execute should close any remaining open
)	- can only be added after a digit while parentheses depth > 0
	- decrements parentheses depth count
.	- can only be added after a digit
	- can not be added twice to same sequence of digits
Neg	- can only be added to sequence of digits
	- adds a space to show difference from '-' operator
	- backspace should remove space and '-'
Opr - can only be adde after a digit, ')', or '^'
	- execute should close any remaining open with 1 for '*/%' and 0 for '+-'
Dgt - can only be added after operator, '(', or '^'
Fcn - can only be added after operator, '(', or '^'
	- increments parentheses depth count
C	- Set Pre/Cur to default
CE	- Set Cur to default
BS	- Remove 1 character at a time
	- Remove '-' and space with last digit
	- If current is empty, display 0
Exe	- 