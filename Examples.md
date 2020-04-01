## Examples
The following are some examples of the different APIs.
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



