# Option API Examples
`Option API` is a higher level API than `Getopt API` discussed in the introduction. With `Options` there is no need for loops or case statements to consume the command line state into your application.

The following examples are presented in this section:
1. *Example 3* - simple options using basic setup
1. *Example 4* - bean options using primitive types
1. *Example 5* - bean options using collections, arrays and enums
1. *Example 6* - custom error handler
1. *Example 7* - property options defined using standard java `Properties` object
### Example 5 - Collections, arrays and enums
```java
```
### Example 6 - Custom error handler
```java
/*
 * Optional is set if no errors occur, otherwise our custom error handler is 
 * called and Optional is empty {@code argsOption == Option.empty()}
 */
Optional<Args> argsOptional = BeanArgs.ofOptional(argv, Example6.class, exception -> {
	
	/* this is the error handler code, we simply print out the error */
	Args.printError(exception);
});

if (argsOptional.isPresent()) {
	final Args args = argsOptional.get();

	/* Print out the state object fields */
	System.out.println("-- Example 6 - matched options:");
	args.getMatchedOptions().forEach(System.out::println);
	System.out.println();

	System.out.println("Unmatched options:");
	args.getUnmatchedOptions().forEach(System.out::println);
	System.out.println();

	/* Anything that was unmatched by the parser is stored here */
	System.out.println("Unmatched args:");
	args.getUnmatchedArgs().forEach(System.out::println);
	System.out.println();
}
```
### Example 7 - Using standard java `Properties`
```java
final Properties properties = new Properties();
properties.setProperty("filenames", "");
properties.setProperty("write-on-exit", "");

/* Implicit error handler is Arg::printError, Optional is empty on any errors */
final Optional<Args> argsOptional = PropertiesArgs.ofOptional(argv, properties);
if (argsOptional.isPresent()) {
	final Args args = argsOptional.get();

	/* Print out the state object fields */
	System.out.println("-- Example 7 - matched options:");
	args.getMatchedOptions().forEach(System.out::println);
	System.out.println();

	System.out.println("Unmatched options:");
	args.getUnmatchedOptions().forEach(System.out::println);
	System.out.println();

	System.out.printf("Example 7: Properties=" + properties);
}
```
Input:
```
shell: --filenames=f1,f2,f3,f4,f5 --write-on-exit
```

Output:
```
-- Example 7 - matched options:
Option [name='write-on-exit', arg-optional, matches=1, Properties [write-on-exit], type=String]
Option [name='filenames', value='f1,f2,f3,f4,f5', arg-optional, matches=1, Properties [filenames], type=String]

Unmatched options:

Example 7: Properties={write-on-exit=1, filenames=f1,f2,f3,f4,f5}
```