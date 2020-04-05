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
/** Set options as beans in this object */
private static class CmdlineState {

	/**
	 * Enums are auto registered with {@code OptionsRegistry} and constants 
	 * are selected using case insensitive comparison with command line args
	 */
	public enum Priority {
		LOW,
		MEDIUM,
		HIGH,
	}

	/* Collection option */
	@Arg
	List<String> filenames = new ArrayList<>();

	/* Array option */
	@Arg
	String[] names;

	@Arg
	Collection<Integer> primes;

	/* enum option, case is ignored */
	@Arg
	Priority priority;

	/* Array of enums */
	@Arg
	Priority[] priorities;

	/* setter based option; see private setFilename() */
	String binary;

	/* Setter methods as options work fine as well */
	@Arg(name = "binary")
	private void setBinaryFileNames(String file) {
		this.binary = file;
	}

}

public static void main(String[] argv) {
	argv = new String[] { // Overri", "de for example consistency

			/* long options */
			"--binary=binary1",

			"--filenames=filename1",
			"--filenames=filename2,f3,f4,f5",

			"--names=John,Peter",
			"--names=Julia,Katie",

			"--priority=low",
			"--priorities=medium,high",

			"--primes=3,5,7",
			"--primes=11",
	};

	try {
		/* Our option state container. Each field defines an option */
		final CmdlineState cmdlineState = new CmdlineState();

		/* Setup and parse the command line arguments */
		final Args args = BeanArgs.of(argv, cmdlineState);

		/* Print out the state object fields */
		System.out.println("-- Example 5 - matched options:");
		args.getMatchedOptions().forEach(System.out::println);

		System.out.println("Unmatched options:");
		args.getUnmatchedOptions().forEach(System.out::println);

		assert cmdlineState.binary.equals("binary1");

		/* Anything that was unmatched by the parser is stored here */
		System.out.println("Unmatched args:");
		args.getUnmatchedArgs().forEach(System.out::println);
		/* etc... */

	} catch (UnrecognizedArgException e) {
		System.err.printf("Error: %s%n", e.getMessage());
		printUsage();

		System.exit(1);
	} catch (InvalidArgException e) {
		System.err.printf("Error: %s%n", e.getMessage());
		printUsage();

		System.exit(1);

	} catch (OptionException e) {
		System.err.printf("%s: %s%n", e.getClass().getSimpleName(), e.getMessage());
		System.exit(2);
	}
}

private static void printUsage() {
	System.err.println("Usage: Example5"
			+ " --binary binary1"
			+ " [--filenames files[,...]]"
			+ " [--names name[,...]]"
			+ " [--priority lo|medium|high]"
			+ " [--priorities <priority>[,...]]"
			+ " [--primes prime_number[,...]]"
			+ "");
}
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