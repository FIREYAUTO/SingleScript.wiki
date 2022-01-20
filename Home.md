# SingleScript Home

See the **readme.md** file to know more about what SingleScript is.

# JavaScript Functions

### RunCode

```js
/*
Environment is the global environment used in the code
*/
RunCode(Code: string, Environment: {}, Settings: {PrintTokens:<true|false>, PrintAST:<true|false>})
```

# Default Environment

```js
const Library = {
    l:function(...a){
        document.write(...a);
    },
    D:document,
    W:window,
};

Library.E = Library;
```