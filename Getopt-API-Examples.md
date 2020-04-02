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