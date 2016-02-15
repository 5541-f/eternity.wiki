|Use Case|Description|
|---|---|
|Use of digits| - Digits can be added at any time
|Use of functions| - Functions can be added anywhere <br /> - Functions take a take a single argument <br /> - Follow parenthesis open, close, and default (0) rules
|Errors| - Display ERROR in current and description in previous, reset both empty

|Pre	- Default set to 0
	- Default displays empty
	- Scrollable vertically
	- Long press opens prompt to copy to current
|Cur	- Default set to empty
	- Default displays 0
	- Scrollable horizontally
|(	- can only be added after an operator, '(' or '^'
	- increments parentheses depth count
	- execute should close any remaining open
|)	- can only be added after a digit or ')' while parentheses depth > 0
	- decrements parentheses depth count
|.	- can only be added after a digit
	- can not be added twice to same sequence of digits
|Neg	- can only be added to sequence of digits
	- adds a space to show difference from '-' operator
	- backspace should remove space and '-'
	- can be removed
|Opr	- can only be adde after a digit, ')', or '^'
	- execute should close any remaining open with 0
|Dgt	- can only be added after operator, '(', or '^'
|Fcn	- can only be added after operator, '(', or '^'
	- increments parentheses depth count
|C	- Set Pre/Cur to default
|CE	- Set Cur to default
|BS	- Remove 1 character at a time from current
	- Remove '-' and space with last digit
	- If current is empty, display 0
	- should remove function and ( accordingly
|Exe	- If current begins with a operator, append to previous and execute
	- If current begins NOT with an operator, overwrite previous and execute
	- If current is empty, return
	- If $ is '(', '.' or operator, append 0
	- If parentheses depth > 0, append ) until 0
	- Set/display previous to value of current; set/display current to execution of previous