## Getopt API Examples
The following are examples of the simple `Getopt` API. Getopt API, distributed in the `EasyLibs Getopt` package, is the smallest in physical size of roughly **14KB** in size and is made up of just two main java classes.

This page has the following examples:
1. *Example 1* - Getopt short options, where only the short posix single dash options are used
1. *Example 2* - Getopt short and long options are both used

#### Example 1 - Getopt API for short options 
This example demostrates how to use the getopt API. You will notice this is low level and a bit manual, just like the \*linx version is. However the footprint for this
API is tiny and very simple to use.

There are minor differences between the \*linx API version and this java implementation. For one, the short option description string is passed to the constructor. Secondly the  `parseArgs(String[] args)` method is called for the command line argv array. Lastly the  `getopt()` method is called without arguments but all these are minor changes which made more sense for Java programming language and are relatively very minor changes.

```java
package org.easylibs.options.examples;

import org.easylibs.getopt.PosixGetopt;

public class Example1 {

	public static void main(String[] args) {
		args = new String[] {
				"-n",
				"-t",
				"200",
				"john",
		};

		System.out.println("-- Example 1:");
		
		final PosixGetopt options = new PosixGetopt("nt:");
		options.parseArgs(args);

		int flags = 0;
		int nsecs = 0;
		int tfnd = 0;
		
		
		char opt;
		while ((opt = options.getopt()) != PosixGetopt.NO_MORE_OPTIONS) {
			switch (opt) {

			case 'n': {
				flags = 1;
				break;
			}

			case 't': {
				nsecs = Integer.parseInt(options.optarg());
				tfnd = 1;
				break;
			}

			default: /* '?' */
				System.err.printf("Usage: %s [-t nsecs] [-n] name%n", "Example1");
				System.exit(1);
			}
		}
```
```java
		System.out.printf("flags=%d; tfnd=%d; nsecs=%d; optind=%d%n", flags, tfnd, nsecs, options.index());

		if (options.index() >= args.length) {
			System.err.println("Expected argument after options");
			System.exit(1);
		}

		System.out.printf("name argument = %s%n", args[options.index()]);

		/*
		 * Next step: Example 2 - long options
		 * 
		 * Short options are great but if you need more expanded capabilities Example 2
		 * shows how to add long-options to getopts.
		 */

	}

}

```

#### Example 2 - Getopt API for long options 
Just like the *Linux* counter part, this API accepts long options. A second class is
introduced `PosixLongOption`which defines each long option used with getopts.

```java
package org.easylibs.options.examples;

import java.util.concurrent.atomic.AtomicReference;

import org.easylibs.getopt.PosixGetopt;
import org.easylibs.getopt.PosixLongOption;
import org.easylibs.getopt.PosixLongOption.HasArg;

public class Example2 {

	public static void main(String[] args) {
		args = new String[] {

				/* short options */
				"-a",
				"-b",
				"-c",
				"c-argument",
				"-d",
				"d-argument",
				"-0",
				"-1",
				"-2",

				/* long options */
				"--add",
				"123",
				"--append",
				"--delete=456",
				"--verbose",
				"--create",
				"789",
				"--file",
				"filename1",
				"-c",
				"987",

				/* non-option arguments */
				"hello",
				"there",
		};
```
```java
		/*
		 * We set the long option that was selected on the command line. Instead of
		 * index into options array as specified in the linux getopt(3) version, we
		 * dispatch to a callback which sets the long option in this reference.
		 */
		final AtomicReference<PosixLongOption> selected = new AtomicReference<>();

		final PosixLongOption[] longopts = {
				new PosixLongOption("add", HasArg.REQUIRED),
				new PosixLongOption("append", HasArg.NO),
				new PosixLongOption("delete", HasArg.REQUIRED),
				new PosixLongOption("verbose", HasArg.NO),
				new PosixLongOption("create", HasArg.REQUIRED, 'c'), // With short option
				new PosixLongOption("file", HasArg.REQUIRED),
		};

		System.out.println("-- Example 2:");

		/*
		 * Combine shortopts with long options. Both are matched. On long option match
		 * use the callback interface, to which we supply a lambda method reference.
		 */
		final PosixGetopt options = new PosixGetopt("abc:d:012", longopts, selected::set);
		options.parseArgs(args);
```
```java
		char opt;
		while ((opt = options.getopt()) != PosixGetopt.NO_MORE_OPTIONS) {
			switch (opt) {

			case PosixGetopt.LONG_OPT: {
				final PosixLongOption loption = selected.get();

				System.out.printf("option '%s'", loption.name());
				if (loption.getHasArg() != HasArg.NO) {
					System.out.printf(" with arg '%s'", options.optarg());
				}
				System.out.println();

				break;
			}
```
```java
			case '0':
			case '1':
			case '2': {
				System.out.printf("option '%s'%n", "" + opt);
				break;
			}

			case 'a': {
				System.out.printf("option 'a'%n");
				break;
			}

			case 'b': {
				System.out.printf("option 'b'%n");
				break;
			}

			case 'c': {
				System.out.printf("option 'c' with value '%s'%n", options.optarg());
				break;
			}

			case 'd': {
				System.out.printf("option 'd' with value '%s'%n", options.optarg());
				break;
			}

			default: /* '?' */
				System.err.printf("Usage: %s [-a|-b|-0|-1|-2] [-c arg] [-d arg]%n", "Example2");
				System.err.printf("      "
						+ " [--add element]"
						+ " [--append]"
						+ " [--delete arg]"
						+ " [--verbose]"
						+ " [--create arg]"
						+ " [--file arg]"
						+ "%n");
				System.exit(1);
			}
		}
```
```java
		/*
		 * index() has the current index within the args array which is the first
		 * unmatched arg
		 */
		if (options.index() < args.length) {
			System.out.print("non-option ARGV-elements: ");

			/* index(1) method increments the index by 1 into the args array */
			while (options.index() < args.length) {
				System.out.printf("%s ", args[options.index(1)]);
			}

			System.out.println();
		}

		/*
		 * Next step: Example 3 - Args and Option API
		 * 
		 * Getopts is low level, but legacy API works great in certain cases, especially
		 * when not dealing with too many options. Example 3 shows how to use a more
		 * modern level API using user defined Option API.
		 */
	}
}
```

### Example 3 - Options API
A more modern API that allows custom options and their properties to be created and managed without having to go through using switch statements and maintaining lots of arg state yourself. 

```java
package org.easylibs.options.examples;

import java.util.List;
import java.util.Optional;

import org.easylibs.options.Args;
import org.easylibs.options.InvalidOptionArgException;
import org.easylibs.options.Option;
import org.easylibs.options.UnrecognizedOptionException;

public class Example3 {

	public static void main(String[] args) {
		args = new String[] {

				/* short options */
				"-abd",
				"d-argument",
				"-0",
				"-1",
				"-2",

				/* long options */
				"--add",
				"123",
				"--append",
				"--delete-float=3.141952",
				"--delete-double=3.141952",
				"--verbose",
				"--create",
				"789",
				"-c",
				"987",
				"--file",
				"filename1",

				/* non-option arguments */
				"--",
				"hello",
				"there",
		};
```
```java
		try {

			/* Setup and parse the command line arguments */
			final Args parsed = Args.of()
					.setArgs(args)

					/* Short options */
					.add(Option.of("a"))
					.add(Option.of("b"))
					.add(Option.of("c", int.class))
					.add(Option.of("d", String.class))
					.add(Option.of("0"))
					.add(Option.of("1"))
					.add(Option.of("2"))

					/* Long options */
					.add(Option.of("add", int.class))
					.add(Option.of("append"))
					.add(Option.of("delete-float", float.class))
					.add(Option.of("delete-double", double.class))
					.add(Option.of("verbose"))
					.add(Option.of("create", int.class))
					.add(Option.of("file", String.class))

					/* Parse ARGs and match options */
					.parse();
```
```java
			/* All matched options */
			System.out.println("-- Example 3:");
			System.out.println("Matched options:");
			final List<Option<?>> matched = parsed.getMatchedOptions();
			matched.forEach(System.out::println);

			/* Anything that was unmatched by the parser is stored here */
			System.out.println("Unmatched args:");
			final List<String> unmatched = parsed.getUnmatchedArgs();
			unmatched.forEach(System.out::println);
```
```java
			/* 2 ways to work with user options: getOption or findMatched */

			/*
			 * Find methods always return a java Optional. Unmatched option with no command
			 * line match, the returned optional will be empty, otherwise the Optional will
			 * have the option with the commanline arg/value.
			 */
			final Optional<Option<Boolean>> a = parsed.findMatched("a", boolean.class);
			a.ifPresent(opt -> System.out.println("Option A is found!"));

			/* Get method will throw unchecked OptionNotFoundException if not found */
			final Option<Integer> add = parsed.getOption("add", int.class);
			if (add.isPresent()) {
				System.out.printf("add this amount %d%n", add.value());
			}
```
```java
		} catch (UnrecognizedOptionException | InvalidOptionArgException e) {
			System.err.printf("Usage: %s [-a|-b|-0|-1|-2] [-c arg] [-d arg]%n", "Example3");
			System.err.printf("      "
					+ " [--add element]"
					+ " [--append]"
					+ " [--delete-float arg]"
					+ " [--delete-double arg]"
					+ " [--verbose]"
					+ " [--create arg]"
					+ " [--file arg]"
					+ "%n");
			System.exit(1);
		}

		/*
		 * Next step: Example 4 - working with beans
		 * 
		 * A much easiest way to deal with many options is using the BeanOption API.
		 * Example 4 demostrates its usage.
		 */
	}
}
```
### Example 4 - BeanOption API
Simplifying even further the creation of options using standard java beans. Turn at class field into a option by annotating it using the `@Arg` annotation. You can also annotate the declaring class which will implicitly make all fields, annotated or not, options.

The key new method in Example 4 is the `Args.addAllBeans(Object...container)` method. The container can be any of the following in any combination:
1. Static class - ie. addAllBeans(MyClass.class)
1. Dynamic object - ie. addAllBeans(new MyObject())
1. An array of containers - ie. addAllBeans(MyClass.class, new MyObject())
1. A collection of containers - ie. addAllBeans(Arrays.asLIst(MyClass.class, new MyObject()))
1. Or a combination of any of those recursively discovered and used
+ ie. addAllBeans(MyClass.class, new Object[] {MyClass2.class, new MyObject()}, Arrays.asList(MyClass3.class))

 
```java
package org.easylibs.options.examples;

import java.util.List;

import org.easylibs.options.Arg;
import org.easylibs.options.Args;
import org.easylibs.options.InvalidOptionArgException;
import org.easylibs.options.UnrecognizedOptionException;

public class Example4 {

	/*
	 * Note that we could've set the @Arg annotation on the class type which would
	 * automatically make all fields options. For clarity, we annotated each field
	 * and setter individually.
	 */
	private static class CmdlineState {

		@Arg
		boolean a;
		
		@Arg
		static boolean b;
		
		@Arg
		String d;

		@Arg(name = "0")
		boolean zero;
		
		@Arg(name = "1")
		boolean one;
		
		@Arg(name = "2")
		boolean two;

		@Arg
		int add;
		
		@Arg
		boolean append;
		
		@Arg
		float deleteFloat;
		
		@Arg
		double deleteDouble;
		
		@Arg
		boolean verbose;
		
		@Arg
		int create;
		
		@Arg
		int c;

		String file;

		/* Setter methods as options work fine as well */
		@Arg(name = "file")
		private void setFilename(String file) {
			this.file = file;
		}
```
```java
		@Override
		public String toString() {
			return "CmdlineState [a=" + a + ", b=" + b + ", d=" + d + ", zero=" + zero + ", one=" + one + ", two=" + two
					+ ", add=" + add + ", append=" + append + ", deleteFloat=" + deleteFloat + ", deleteDouble="
					+ deleteDouble + ", verbose=" + verbose + ", create=" + create + ", c=" + c + ", file=" + file
					+ "]";
		}
	}
```
```java
	public static void main(String[] args) {
		args = new String[] { // Override for example consistency

				/* short options */
				"-abd",
				"d-argument",
				"-0",
				"-1",
				"-2",

				/* long options */
				"--add",
				"123",
				"--append",
				"--delete-float=3.141952",
				"--delete-double=3.141952",
				"--verbose",
				"--create",
				"789",
				"-c",
				"987",
				"--file",
				"filename1",

				/* non-option arguments */
				"--",
				"hello",
				"there",
		};
```
```java
		/*
		 * In this example we are going to use bean API to store our option values.
		 * Beans extend regular SimpleOption but in addition to setting the value with
		 * the option they also set the value in a container object or class. Each field
		 * or bean setter method corresponds to an option. Annotation Arg is used to
		 * mark and modify certain option attributes as well within the code.
		 */
		try {
			/* Our option state container. Each field defines an option */
			final CmdlineState cmdlineState = new CmdlineState();

			/* Setup and parse the command line arguments */
			final List<String> unmatched = Args.of()

					/* These are the args from the command line we are going to parse */
					.setArgs(args)

					/*
					 * The container cmdlineState is scanned and options are created for each
					 * annotated field
					 */
					.addAllBeans(cmdlineState)

					/* Do the command line parsing */
					.parse()

					/* Return a list of all unmatched args at the end of the command line */
					.getUnmatchedArgs();
```
```java
			/* Print out the state object fields */
			System.out.println("-- Example 4:");
			System.out.println(cmdlineState);

			/* Anything that was unmatched by the parser is stored here */
			System.out.println("Unmatched args:");
			unmatched.forEach(System.out::println);

			/* The matched command line option values are set in the bean container */
			assert cmdlineState.d.equals("d-argument");
			assert cmdlineState.a == true;
			assert CmdlineState.b == true; // Static fields work just the same
			assert cmdlineState.c == 987;
			assert cmdlineState.add == 123;
			assert cmdlineState.file.equals("filename1");
			assert cmdlineState.verbose == true;
			/* etc... */

		} catch (UnrecognizedOptionException | InvalidOptionArgException e) {
			System.err.printf("Usage: %s [-a|-b|-0|-1|-2] [-c arg] [-d arg]%n", "Example4");
			System.err.printf("      "
					+ " [--add element]"
					+ " [--append]"
					+ " [--delete arg]"
					+ " [--verbose]"
					+ " [--create arg]"
					+ " [--file arg]"
					+ "%n");
			System.exit(1);
		}
	}
}
```
