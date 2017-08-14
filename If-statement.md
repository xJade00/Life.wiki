`If` statements are supported, in a sense.

`If` statements are written as such:
```
if(methodThatReturnsBoolean(args)) < whatToRunAfter() >
```

And can be chained:
```
if(methodOne()) < if(methodTwo()) < > >
```
Make sure you do NOT do `if(methodTwo()) < >>`. `<<` and `>>` are for `for` statements.

It will not work as
```
if(methodThatReturnsBoolean(args)) <
whatToRunAfter()
>
```

Or
```
if(methodThatReturnsBoolean(args))
<
whatToRunAfter()
>
```
Due to a limitation in my design. This will (hopefully) be fixed in the future.

You can either use any custom made method of yours (checking if a user has a certain permission, or something), or use one of the methods from the Standard Library (anything suffixed with `(Stdlib)`) that return a `boolean`.
