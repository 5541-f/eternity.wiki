|Use Case|Description
|---|---
|Pre|- Default set to 0 <br />- Default displays empty <br />- Scrollable vertically <br />- Long press opens prompt to copy to current
|Cur|- Default set to empty <br />- Default displays 0 <br />- Scrollable horizontally
|(|- can only be added after an operator, '(' or '^' <br />- increments parentheses depth count <br />- execute should close any remaining open
|)|- can only be added after a digit or ')' while parentheses depth > 0 <br />- decrements parentheses depth count
|.|- can only be added after a digit <br />- can not be added twice to same sequence of digits
|Neg|- can only be added to sequence of digits <br />- adds a space to show difference from '-' operator <br />- backspace should remove space and '-' <br />- can be removed
|Opr|- can only be adde after a digit, ')', or '^' <br />- execute should close any remaining open with 0
|Dgt|- can only be added after operator, '(', or '^'
|Fcn|- can only be added after operator, '(', or '^' <br />- increments parentheses depth count
|C|- Set Pre/Cur to default
|CE|- Set Cur to default
|BS|- Remove 1 character at a time from current <br />- Remove '-' and space with last digit <br />- If current is empty, display 0 <br />- should remove function and ( accordingly
|Exe|- If current begins with a operator, append to previous and execute <br />- If current begins NOT with an operator, overwrite previous and execute <br />- If current is empty, return <br />- If $ is '(', '.' or operator, append 0 <br />- If parentheses depth > 0, append ) until 0 <br />- Set/display previous to value of current; set/display current to execution of previous
|Errors| - Display ERROR in current and description in previous, set both to default