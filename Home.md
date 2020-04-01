# EasyLibs Command Line Parser
A minimalist command line argument parsing and configuration library for the Java environment. 

The primary purpose of this library is to parse command line arguments using established GNU/Posix starndards. Its secondary objective is to fit into different projects by providing 3 levels of API for controlling the physical size of the code. Thirdly, provides generic configuration options such as reading confgis form various sources, such as XML, Java properties and environment or a combination of all.
## Three API Levels
This library has 3 progressively more advanced layers of API for command line parsing of supplied argument array each of which is distributed in its own software package. 

The primary reason for this, is library size and the sophistication needed. Most developers are mainly concerned with library size and do not need a lot of the more advanced features which may be offered.
### Summary of the APIs
1. **Getopt API** *(~14KB) *- a 2 class API which follows closely the Unix/Linux GNU Getopt api **see getopt(3)**
 of the linux manpage
1. **Options API** *(~35KB)* -adds a java layer of easy to use API such as *BeanOptions* for setting options directly into class fields and setters
1. **Parser API*** (~80KB)* - adds another layer of sophysticated API where options can be grouped into groups in a tree group and option graph. Additionally mutliple commandline dialects can be provided such as Windows' command line options. Large configuration sets can be imported from text files which make it super easy to define large sets of options. For example, the entire GCC/G++ command line options can be found under the example directory, where each option is described one per line as a short definition. Additionally the commands are grouped into groups and super-compound options.

> **Note**: each package is standalone and contains all of the prerequisites. Upgrading from lower level API to higher is easy by just replacing the distribution package with the API level needed. Code will not break during such upgrades. 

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
				"-t", "200",
				"john",
		};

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
				"-c", "c-argument",
				"-d", "d-argument",
				"-0",
				"-1",
				"-2",

				/* long options */
				"--add", "123",
				"--append",
				"--delete=456",
				"--verbose",
				"--create", "789",
				"--file", "filename1",
				"-c", "987",

				/* non-option arguments */
				"hello",
				"there",
		};

		/* We set the long option that was selected on the command line. Instead of index
		 * into options array as specified in the linux getopt(3) version, we dispatch to a callback
		 * which sets the long option in this reference.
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

		/* Combine shortopts with long options. Both are matched. On long option match use
		 * the callback interface, to which we supply a lambda method reference.  */
		final PosixGetopt options = new PosixGetopt("abc:d:012", longopts, selected::set);
		options.parseArgs(args);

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
				System.err.printf(
						"      "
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

		/* index() has the current index within the args array which is the first unmatched arg */
		if (options.index() < args.length) {
			System.out.print("non-option ARGV-elements: ");

			/* index(1) method increments the index by 1 into the args array */
			while (options.index() < args.length) {
				System.out.printf("%s ", args[options.index(1)]);
			}

			System.out.println();
		}
	}

}
```


