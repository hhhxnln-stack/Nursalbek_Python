# Nursalbek_Python
# LastName_Python

Test task in Python.

## Run

```bash
python main.py
```

The program works through the console — enter data, get results.

## What it does

1. Enter a number — if > 7, prints "Hello".
2. Enter a name — if "John", prints "Hello, John", otherwise "There is no such name".
3. Enter an array of numbers — prints the ones divisible by 3.

## Example

```
Enter a number: 10
Hello

Enter a name: John
Hello, John

Enter array elements: 3 5 9 12 7
Multiples of 3: [3, 9, 12]
```

## Bracket sequence

Given: `[((())()(())]]`

**Is it correct?** No.

**Why?** It opens with `[` but ends with `]]` , the round brackets inside are not closed properly. Wrong closing order.

**Fix:** change the ending `]]` to `))]` ,  add one `)` to close the open round bracket, then `]` closes the square one.

**Corrected:** `[((())()(()))]`

## Author
Nursalbek Fariza
