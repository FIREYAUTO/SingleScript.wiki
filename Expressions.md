# Expressions

Expressions are parts of code that allow interactions between things and more. There are multiple types of expressions, and I will go over each type in their respected category. There are basic expressions and complex expressions.

## Basic Expressions
***

Basic expressions are tokens that start expressions. They allow complex expressions to branch off of them. There are many different basic expressions, and it may be complex due to some of the same tokens being used in statements and complex expressions.

### Identifiers

Identifiers are basically just variable names, for example: `x` is an identifier while `"x"` is not.

### Constants

Constants are things like strings and numbers. Strings are declared by using the double quote token. `"You put your text inside them"`. Numbers on the other handle use an apostrophe. `'You put your number inside here'`

### Parentheses

Parentheses allow you to control expressional parsing. They are one of the most important expressions in programming.

```
( <Expression> )
```

### Not Operator

The not operator `!` allows you to inverse booleans or get the opposite of a current expression; the result of which is always a boolean.

```
! <Expression>
```

### Length Operator

The length operator `?` allows you to get the length of the constant or array after. 

```
? <Constant | Array>
```

### Type Operator

The type operator `$` returns the type of the expression after. An example would be `$"Hi"`, the result of this is `"string"`.

```
$ <Expression>
```

### Prime Operator

The prime operator `^` returns whether or not the number after is a prime number.

```
^ <Number>
```

### Unary Negation Operator

The unary negation operator `-` returns the negative of the expression after.

```
- <Expression>
```

### Shorthand Variable Update Operator

The shorthand variable update operator `%` allows you to update a variable with it's value parsed with the complex expression after. An example would be `%x+'1'`, this would set `x` to `x` plus 1.

```
% <Variable Name> <Complex Expression>
```

### New Operator

The new operator `+` allows you to create a new class with given parameters.

```
+ <Class Name> (<...Arguments>)
```

***
## Complex Expressions

Complex expressions are expressions that branch off of basic expressions. They have a majority of the language functionality ranging from logical operations to calling functions.

### Math Operators

Math operators allow you to do mathematical calculations.

```
<Expression> + <Expression>    "Add operator will add the two expressions"
<Expression> - <Expression>    "Sub operator will subtract the two expressions"
<Expression> * <Expression>    "Mul operator will multiply the two expressions"
<Expression> / <Expression>    "Div operator will divide the two expressions"
<Expression> ^ <Expression>    "Pow operator will return the first expression to the power of the second expression"
<Expression> % <Expression>    "Mod operator will return the modulus of the two expressions"
```

### Conditional Operators

Conditional operators allow expressional checking for conditions and more.

```
<Expression> : <Expression>    "Equals operator will return a boolean if both expressions are equal"
<Expression> > <Expression>    "Greater than operator will return a boolean if the first expression is greater than the second expression"
<Expression> < <Expression>    "Less than operator will return a boolean if the first expression is less than the second expression"
```

### Logical Operators

Logical operators allow you to use logic on expressions.

```
<Expression> & <Expression>    "And operator will return expression one and expression two"
<Expression> | <Expression>    "Or operator will return expression one or expression two"
```