# Statements

Statements are the beginning letters in code, it defines a variety of things from if statements to loops.

# Variable Declaration

```
@<Name> = <Expression>    "Declares a variable"
<Name> = <Expression>     "Updates a variable"
```

# If Statements

```
? <Expression>    "If Statement"
    <Code Block>
| <Expression>    "Else If Statement"
    <Code Block>
>                 "Else Statement"
    <Code Block>
```

# Iteration Loop

```
: <<Variable Names>> <Expression> {
    "First variable is the Key"
    "Second variable is the Value"
}
```

# Repeat Loop

```
~ <<Variable Names>> <Amount|Expression> {
    "First variable is the current iteration number"
    "Second variable is the max iteration number"
}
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