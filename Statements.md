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

# Variable Declaration

```
@<Name> = <Expression>    "Declares a variable"
<Name> = <Expression>     "Updates a variable"
```

# Function Declaration

```
# <Variable Name> (<Parameters>) 
    <Code Block>

# (<Parameters>)
    <Code Block>
```

# Return & Break

```
< <Expression>    "Returns the given expression in the function"
>                 "Breaks the current loop"
```