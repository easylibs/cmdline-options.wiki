# Easylibs Command Line Parser
A minimalist command line argument parsing and configuration library for the Java environment. 

The primary purpose of this library is to parse command line arguments using established GNU/Posix starndards. Its secondary objective is to fit into different projects by providing 3 levels of API for controlling the physical size of the code. Thirdly, provides generic configuration options such as reading confgis form various sources, such as XML, Java properties and environment or a combination of all.
## Three API Levels
This library has 3 progressively more advanced layers of API for command line parsing of supplied argument array each of which is distributed in its own software package. 

The primary reason for this, is library size and the sophistication needed. Most developers are mainly concerned with library size and do not need a lot of the more advanced features which may be offered.
### Summary of the APIs
1. *Getopt SDK* (~10KB)- a 2 class API which follows closely the Unix/Linux GNU Getopt api [getopt(3)](https://linux.die.net/man/3/getopt "getopt(3)") of the linux manpage
1. *Options SDK* (~50KB) -adds a java layer of easy to use API such as *BeanOptions* for setting options directly into class fields and setters
1. Experimental: *Option Groups SDK* (~80KB) - adds another layer of sophisticated API where options can be grouped into groups in a tree group and option graph. Additionally multiple command-line dialects can be provided such as Windows' command line options. Large configuration sets can be imported from text files which make it super easy to define large sets of options. For example, the entire GCC/G++ command line options can be found under the example directory, where each option is described one per line as a short definition. Additionally the commands are grouped into groups and super-compound options.

> **Note**: each package is standalone and contains all of the prerequisites. Upgrading from lower level API to higher is easy by just replacing the distribution package with the API level needed. Code will not break during such upgrades. 
## Introduction
### Options API
The `Options` API is defined by three main interfaces:
1. `Args` interface - focal point of your application where all the options are defined and command line arguments are parsed
1. `Option` interface - provides factory methods for creating simple user options which will be initialized with values from the command line, where appropriate
1. `BeanOption` interface - 

# Next Step
[Next Page](https://github.com/easylibs/cmdline-options/wiki/Getting-Started)