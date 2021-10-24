## Getting Started with Using `Options`
Using options package is a two step process
1. Configure `Options` which will be used to configure the parser
1. Configure a command line parser `Args` with the user defined `Options`

### Bean Options
The easiest way to create `Options` and a parser `Args` is to utilize class members as beans. 
```java
public class AppOptions {
  @Arg private int optionA;
  @Arg private String optionB;
}
AppOptions app = new AppOptions();
Options options = new Options.Builder().fromBeans(app).build();
```
creates our `Options` directly from the class members in the `app` object. Secondly we create a `Args` command line parser and give it the command line args.
```java
String[] argv = {"--optionA=123", "--optionB", "secondArg"};
Args args = Args.of(argv, options);

System.out.printf("optionA=%d, optionB=%s%n", app.optionA, app.optionB);
```
### Bean factory method
An even faster way is to combine into a `Options` definition and `Args` parsing into a single step
```java
Args args = Args.of(argv, app);
```
```java
public class AppOptions {
  @Arg private int optionA;
  @Arg private String optionB;
}
AppOptions app = new AppOptions();
Args args = Args.of(argv, app);
```
This will parse the command line.

```java
System.out.printf("optionA=%d, optionB=%s%n", app.optionA, app.optionB);
```
Now we can access the command line arguments and options directly from our class member fields.
```java
args.forEach(System.out::println);
```
alternatively we can access each `matched` option manually. The `Args.forEach(Consumer<Option<?> action)` method
iterates over all matched options by the parser and calls on user supplied action.