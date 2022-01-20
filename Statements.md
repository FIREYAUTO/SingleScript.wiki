# Statements

Statements are the beginning tokens in code blocks, they define a variety of things from if statements to loops to classes and more.

# Flow Control

### If Statement

```
? <Expression>    "If Statement"
    <Code Block>
| <Expression>    "Else If Statement"
    <Code Block>
>                 "Else Statement"
    <Code Block>
```

## Loops

### Iterator Loop

```
: <<Variable Names>> <Expression> {
    "First variable is the Key"
    "Second variable is the Value"
}
```

### Repeat Loop

```
~ <<Variable Names>> <Amount|Expression> {
    "First variable is the current iteration number"
    "Second variable is the max iteration number"
}
```

### While Loop

```
$ <Expression> {
    
}
```

### For Loop

```
| <Variable Name> = <Number> ; <Condition> ; <Increment Variable> {

}
```

## Statement Control

### Return & Break

```
< <Expression>    "Returns the given expression in the function"
>                 "Breaks the current loop"
```
***
# Declarations

### Variables

```
@<Name> = <Expression>    "Declares a variable"
<Name> = <Expression>     "Updates a variable"
```

## Functions

```
# <Variable Name> (<Parameters>) 
    <Code Block>

# (<Parameters>)
    <Code Block>
```

## Classes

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