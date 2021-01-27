## Literals

* int → integer values, i.e. 1, 2.
* boolean → true or false
* String → sequences of characters, i.e. “Hello world!”
* null

## Expressions

* Arithmetic → adding/subtracting/multiplying/dividing values of type int, i.e. 1 + 2, 1 + (2 * 3), 1 - (2 / 3)

* Boolean → applying logical/comparison operators to values of type boolean, i.e. true && false, !(1 > 2), !(3 < 4) || (5 < 6)

* String → uses “+” operator to support concatenation between values of type String 

* Assignment → assign values to new or existing variables in the current environment

* If → evaluates true branch if condition is true and else branch if condition is false

* While → while condition is true, evaluates the body

* Break → when used within a while loop, breaks the loop and continues evaluation of the program with the next statement

* Function Declaration → maps the function name to a new function with specified arguments and body in the current environment

* Function Call → retrieves a declared function from the current environment and evaluates the body with the provided argument values

* Print → prints the right-hand expression of the keyword “print” to the console

* Return → can only be used in a function body to break the control flow and return the right-hand expression

* Class Declaration → maps the class name to a new class with specified attributes and methods in the current environment

* Constructor → instantiates a new object of the class, maps the argument values to the object’s attributes, and returns the object

* Attribute Call → returns the specified attribute of the object

* Method Call → calls the specified method on the object

## Grammar

type ::= int | boolean | String | ClassName

program ::= [statement]*

statement ::= expr;

expr ::= SimpleExpression | CommandExpression

SimpleExpression ::= ArithExpression | BoolExpression | StringExpression | ObjExpression

ArithExpression ::= x | n | n + m | n - m | n * m | n / m

BoolExpression ::= x | true | false | b1 && b2 | b1 || b2 | !b1 | n > m | n >= m | n == m | n <= m | n < m

StringExpression ::= x | s | s1 + s2

ObjExpression ::= x | new ClassName([SimpleExpression,]*)

CommandExpression ::= AssnExpression | IfExpression | WhileExpression | BreakExpression | FunctionDeclExpression | FunctionCallExpression | PrintExpression | ReturnExpression | ClassDeclExpression | AttributeCallExpression | MethodCallExpression 

AssnExpression ::= int identifier = ArithExpression |
	boolean identifier = BoolExpression |
	String identifier = StringExpression |
	ClassName identifier = ObjExpression
	

IfExpression ::= if (BooleanExpression) { program } | if (BooleanExpression) { program1 } else { program2 }

WhileExpression ::= while (BooleanExpression) { program }

BreakExpression ::= break

FuncDeclExpression ::= function identifier( [type argIdentifier,]* ) { program }

FuncCallExpression ::= identifier( [SimpleExpression,]* )

PrintExpression ::= print(expr)

ReturnExpression ::= return expr

ClassDeclExpression ::= class identifier { 
[type typeIdentifier;]* 
function identifier( [type argIdentifier,]* ) {
	[super([SimpleExpression,]*);]
	program
}
[FuncDeclExpression;]
}

AttributeCallExpression ::= identifier.identifier[.identifier_n]*

MethodCallExpression ::= identifier.FuncCallExpression

## Notes:
* x represents a variable in the environment
* identifier can only consist of numbers, letters, underscores, and ampersands
* return should only be used within the body of a function/method
* break should only be used within the body of a while loop
* the first method in a class declaration acts as the class constructor and must have the same name as the class 
* ClassName is the name of a user-defined class 
