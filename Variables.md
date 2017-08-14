Variables are such as:
```
var name = info
```
So a sample variable is
```
var name = "MyName"
var age = 4
```

To use any variables you need to `{varName}` (so that things with multiple names don't conflict)
```
var name = "MyName"
log({myName})
```
(using the log method from the [home page](https://github.com/xaanit/Life/wiki))

### Variable Reassignment

It's fairly easy:
```
var name = "MyName"
log({myName})
name = "myOtherName"
log({myName})
```

Output:
```
MyName
myOtherName
```

### Methods

Yes, variables can take methods as assignments.

```
var toSay = sparta()
log({toSay})
toSay = "lol just kidding"
log({toSay})
```

Output:

```
THIS. IS. SPARTA!!!
lol just kidding
```

Assuming the following methods:
```java
@LifeExecutable
public static void log(String str) {
    System.out.println(str);
}

@LifeExecutable
public static String sparta() {
    return "THIS. IS. SPARTA!!!";
}
```