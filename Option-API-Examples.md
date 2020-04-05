# Option API Examples
`Option API` is a higher level API than `Getopt API` discussed in the introduction. With `Options` there is no need for loops or case statements to consume the command line state into your application.

The following examples are presented in this section:
1. *Example 3* - simple options using basic setup
1. *Example 4* - bean options using primitive types
1. *Example 5* - bean options using collections, arrays and enums
1. *Example 6* - custom error handler
1. *Example 7* - property options defined using standard java `Properties` object
### Example 6 - Custom error handler
```java
/*
 * Optional is set if no errors occur, otherwise our custom error handler is called and
 * Optional is empty {@code argsOption == Option.empty()}
 */
final Optional<Args> argsOptional = BeanArgs.ofOptional(argv, Example6.class, exception -> {
	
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

/* Error handling done using static method Args::printError error handler */
final Optional<Args> argsOptional = PropertiesArgs.ofOptional(argv, properties, Args::printError);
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