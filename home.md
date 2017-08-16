Welcome to the Life wiki!

This will describe to you all of the little quirks of using Life. Look on the sidebar for more info.


### Examples
----

Methods.java

```java
public class Methods {
 
  public static void main(String[] args) {
    Parser parser = new Parser();
    parser.register(Methods.class);
    parser.execute("Test.life", new String[] 
        {
          "And this prints from args[0]!", // Index 0
          "4", // Index 1
          "3" // Index 2
        }); // Spread out to get rid of the scroll bar
  }
  
  @LifeExecutable
  public static void log(String str) {
    System.out.println(str);
  }

  @LifeExecutable
  public static void add(int i, int j) {
    System.out.println(i + j);
  }
 
}
```

Test.life:
```
log("Logging!")
log(args[0])
log(args[1], args[2])
```

Output:
```
Logging!
And this prints from args[0]!
7
```
