#Home

Fuckboi is an imperative programming language where the basic keywords are replaced with fuckboi-type sayings. Parsing is done with [Parboiled](https://github.com/sirthias/parboiled) and [ASM](http://asm.ow2.org/) is used to generate the Java bytecode.

## Main method
Every Fuckboi program *must* have a main method. The form is:
```
NETFLIX
[statements]
CHILL
```
The simplest possible Fuckboi program that does nothing

```
NETFLIX
CHILL
```

## Statements

###Printing
The statement `IS IT TOO LATE NOW TO SAY SORRY?` is used to print strings or variables.

Printing a string
```
IS IT TOO LATE NOW TO SAY SORRY? "Hello World"
```
Printing a variable
```
IS IT TOO LATE NOW TO SAY SORRY? myvar
```

###Declaring variables
The only variable type in ArnoldC is a 16bit signed integer. A value must be given to the variable when it is declared.

```
YO variablename
ASL? initialvalue
```

The "macros" `@I LIED` and `@FINALLY THE TRUTH` correspond to the values 0 and 1

Initializing two variables with the values of 0 and 1
```
YO varFalse
ASL? @I LIED
YO varTrue
ASL? @FINALLY THE TRUTH
```

###Assigning variables
Variable assignment is done using the pattern
```
HEY myvar
TINDER firstOperand
[operations]
BYE
```
The `TINDER` sets a value on the top of the stack. The rest of the operations always apply to the current value of the stack which is finally assigned to the `myvar` variable.

####Arithmetic operations
Plus
```
ADD ME operand
```
Minus
```
DON'T DELETE ME operand
```
Multiplication
```
MULTIPLY operand
```
Division
```
DIVIDE AND CONQUER operand
```

All the arithmetic operations have the same precedence.

**Example** `a = (4 + b) * 2`

```
HEY a
TINDER 4
ADD ME b
MULTIPLY 2
BYE
```

####Logical operations

True statements result the value of 1 and false statements the value of 0.

Equal to
```
B'FUL operand
```
Greater than
```
YOU LIFT? operand
```
Or
```
DAMN GIRL operand
```
And
```
KNOCK KNOCK operand
```

**Example** `a = (b + 5) > c`
```
HEY a
TINDER b
ADD ME 5
YOU LIFT? c
BYE
```
**Example** `a = (b || c) && d`
```
HEY a
TINDER b
DAMN GIRL c
KNOCK KNOCK d
BYE
```

###Condition statements
The condition branch is executed if the value is anything other than 0.
####If
`if (value) [statements]`
```
PLEASE? value
[statements]
YOU HAVE NO RESPECT FOR ME
```
####If Else
`if (value) [statements] else [statements]`
```
PLEASE? value
[statements]
BAE
[statements]
YOU HAVE NO RESPECT FOR ME
```

**Example**
```
if(a) print "a is true"
else print "a is not true"
```
```
PLEASE? a
IS IT TOO LATE NOW TO SAY SORRY? "a is true"
BAE
IS IT TOO LATE NOW TO SAY SORRY? "a is not true"
YOU HAVE NO RESPECT FOR ME
```

**Example** The value of the condition statement must be calculated beforehand
`if(a > b) print "a is greater than b"`
```
HEY result
TINDER a
YOU LIFT? b
BYE
PLEASE? result
IS IT TOO LATE NOW TO SAY SORRY? "a is greater b"
YOU HAVE NO RESPECT FOR ME
```
####While
```
STICK AROUND value
[statements]
G2G
```
**Example** A full program printing numbers 1-10
```
NETFLIX
YO isLessThan10
ASL? @FINALLY THE TRUTH
YO n
ASL? 0
STICK AROUND isLessThan10
HEY n
TINDER n
ADD ME 1
BYE
IS IT TOO LATE NOW TO SAY SORRY? n
HEY isLessThan10
TINDER 10
YOU LIFT? n
BYE
G2G
CHILL
```

##Methods
Methods must be defined outside the main method. The method arguments are defined with `MMHMM arg`. The one-liner must be added for each argument separately. `SMILE MORE` at the end of the "method declaration" indicates the method is non-void. `LONG TIME...` is the keyword for RETURN and it can take an operand depending whether the method is void or not.

A void method
```
LISTEN TO ME VERY CAREFULLY methodName
[Statements]
SRY BBY
```

A non-void method that takes two parameters
```
LISTEN TO ME VERY CAREFULLY methodName
MMHMM arg1
MMHMM arg2
SMILE MORE
[Statements]
SRY BBY
```

##Feature examples
More examples can be found from the [test package] (http://github.com/VirenMohindra/Fuckboi/tree/master/src/test/scala/org/fuckboi)

###Printing squares from 1 to 10
```
NETFLIX
YO limit
ASL? 10
YO index
ASL? 1
YO squared
ASL? 1
YO loop
ASL? @FINALLY THE TRUTH
STICK AROUND loop
HEY squared
TINDER index
MULTIPLY index
BYE
IS IT TOO LATE NOW TO SAY SORRY? squared
HEY loop
TINDER limit
YOU LIFT? index
BYE
HEY index
TINDER index
ADD ME 1
BYE
G2G
CHILL
```
###Declaring a modulo function and using it from the main method
```
NETFLIX
YO result1
ASL? 0
YO result2
ASL? 0
YO result3
ASL? 0
YO result4
ASL? 0
GET YOUR ASS HERE result1
SNAP modulo 9 4
IS IT TOO LATE NOW TO SAY SORRY? result1
GET YOUR ASS HERE result2
SNAP modulo 4795 87
IS IT TOO LATE NOW TO SAY SORRY? result2
GET YOUR ASS HERE result3
SNAP modulo 3978 221
IS IT TOO LATE NOW TO SAY SORRY? result3
GET YOUR ASS HERE result4
SNAP modulo 5559 345
IS IT TOO LATE NOW TO SAY SORRY? result4
CHILL

LISTEN TO ME VERY CAREFULLY modulo
MMHMM dividend
MMHMM divisor
SMILE MORE
YO quotient
ASL? 0
YO remainder
ASL? 0
YO product
ASL? 0
HEY quotient
TINDER dividend
DIVIDE AND CONQUER divisor
BYE
HEY product
TINDER divisor
MULTIPLY quotient
BYE
HEY remainder
TINDER dividend
DON'T DELETE ME product
BYE
LONG TIME... remainder
SRY BBY
```