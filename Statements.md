# Statements

Statements are the beginning tokens in code blocks, they define a variety of things from if statements to loops, classes and more.

# Flow Control

### If Statement
The if statement is extremely important for programming. This statement allows you to check whether or not a specific condition is met. If it is, then the block of code after the statement will be executed, otherwise, if an else-if statement is present, it will do the same checks as the if statement. If there is an else statement and none of the previous conditions were met, the code inside the else statement will be executed.

```
? <Expression> {    "If Statement"
    
} | <Expression> {  "Else If Statement"
    
} > {               "Else Statement"
    
}
```

## Loops

### Iterator Loop
The iterator loop is a type of loop that allows you to iterate through objects and arrays. This loop takes 2 variable names, the first being the key/index in the iterated objected, the second being the value in the iterated object. It is necessary for you to have the `<>` around the variable names in this statement.

```
: <<Variable Names>> <Expression> {
    "First variable is the Key"
    "Second variable is the Value"
}
```

### Repeat Loop
The repeat loop is a type of loop that allows you to repeat a block of code a specific amount of times. This loop has optional variables, but two in total. The first variable is the current iteration in the loop, while the second variable is the max amount of iterations the loop will do, basically equal to the expression used. It is necessary to have the `<>` around the variable names in this statement.

```
~ <<Variable Names>> <Amount|Expression> {
    "First variable is the current iteration number"
    "Second variable is the max iteration number"
}
```

### While Loop
The while loop is a standard loop that all programming languages should have. This loop will loop the code block inside only if the conditions are met, aka the expression not being any null value.

```
$ <Expression> {
    
}
```

### For Loop
The for loop is very important if you want a controlled loop to loop through a range of numbers. The first statement is where you declare the variable and what value it begins at. The second statement is the condition to check if the loop should continue running. The third statement is used to increment the variable by any amount you want. The code will be looped as long as the condition is met.

```
| <Variable Name> = <Number> ; <Condition> ; <Increment Variable> {

}
```

## Statement Control

### Return & Break
The return statement allows you to return an expression out of a function, halting the completion for the rest of the code inside the function.

The break statement allows you to exit the current loop, halting its completion.

```
< <Expression>    "Returns the given expression in the function"
>                 "Breaks the current loop"
```
***
# Declarations

### Variables
Programming languages need a way to allow users to define variables. Declaring variables is as simple as using the `@` operator, then declaring a variable. If a variable is declared this way, it will become local to the current stack and will be inherited by all children stacks. If you declare a variable without the `@` operator, it will be created at the top stack, making it global for every stack inside the stack chain. Asynchronous functions may disregard this global variable inheritance if already running.

```
@<Name> = <Expression>    "Declares a variable"
<Name> = <Expression>     "Updates a variable"
```

## Functions
Functions allow users to execute a block of code with specific inputted arguments. Functions have the same behavior as variable inheritance. There are two usage examples below, one being a named function, the other being an anonymous function. A named function will create a variable with the function. An anonymous function will return a function which can be declared as a variable or used elsewhere.

```
# <Variable Name> (<Parameters>) {
    
}

# (<Parameters>) {
    
}
```

## Classes
In this language, classes are the foundation for object oriented programming. Classes allow you to create objects with inherited properties. A class statement requires a variable name and an object after. You must include a `constructor` property that is a function. The `self` parameter in the `constructor` function is the newly created object for the class.

```
= <Variable Name> {
    "constructor" = #(self){
        
    }
    <...Properties>
}
```
***
# Variable Control

### Delete
Deleting variables is a good way to free memory. You can delete variables in this language using the `&` operator at the beginning of a chunk of code.

```
& <VariableName>    "This will delete the variable or an index in an object"
```
***
# Imports & Exports

## Import

```
* <Variable Name> <URL/File Path> {
    
} 
```

### Usage
Using the import statement can be considerably annoying, which is why there is an import that allows you to import more than one module and run a function once all are finished loading. Importing is very important for libraries, as it allows you to create modular code which can be used by anyone using the language.

Notes:
* The code block after the URL in the import statement is only ran when the imported module finishes loading. This means that using this statement will result in the code block running asynchronously from the rest of the code, and everything after will **not** wait until the module loads. 
* You can import modules from the **Imports** folder in this repository without putting the full URL; just put the name of the file without the extension.
## Export

```
. <Variable Name | Constant> <Expression | Value>
```