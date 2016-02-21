|Use Case|Description
|---|---
|Previous Expression|- Default set to 0 <br />- Default displays empty <br />- Scrollable vertically <br />- Long press opens prompt to copy to current
|Current Expression|- Default set to empty <br />- Default displays 0 <br />- Scrollable horizontally
|(|- can only be added after an operator, '(' or '^' <br />- increments parentheses depth count <br />- execute should close any remaining open
|)|- can only be added after a digit or ')' while parentheses depth > 0 <br />- decrements parentheses depth count
|.|- can only be added after a digit <br />- can not be added twice to same sequence of digits
|Negation|- can only be added to sequence of digits <br />- adds a space to show difference from '-' operator <br />- backspace should remove space and '-' <br />- can be removed
|Operators|- can only be added after a digit, ')', or '^' <br />- execute should close any remaining open with 0
|Digits|- can only be added after digit, operator, '(', '.', or '^'
|Functions|- can only be added after operator, '(', or '^' <br />- increments parentheses depth count
|Clear|- Set Pre/Cur to default
|Clear Expression|- Set Cur to default
|Backspace|- Remove 1 character at a time from current <br />- Remove '-' and space with last digit <br />- If current is empty, display 0 <br />- should remove function and ( accordingly
|Execute|- If current begins with a operator, append to previous and execute <br />- If current begins NOT with an operator, overwrite previous and execute <br />- If current is empty, return <br />- If $ is '(', '.' or operator, append 0 <br />- If parentheses depth > 0, append ) until 0 <br />- Set/display previous to value of current; set/display current to execution of previous <br />- On error, display ERROR in current and description in previous; set both to default