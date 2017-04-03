# Multithreading

For this project, you will extend your [[previous project|Project 2]] to support multithreading. You must make a thread-safe inverted index, and use a work queue to build and search an inverted index using multiple threads.

The input and output requirements of this project are identical to the previous project. In addition to the normal testing of your project, you must also compare the execution time of this project to your previous code.

## Functionality

For this project, your code must pass all of the [[previous project requirements|Project 2]] and support the following additional functionality:

- Create a custom read/write lock class that allows multiple concurrent read operations, but non-concurrent write and read/write operations.

- Create a thread-safe inverted index using the custom read/write lock class above.

- Use a work queue to build your inverted index from a directory of files using multiple worker threads. Each worker thread should parse a single HTML file.

- Use a work queue to search your inverted index from a file of multiple word queries (for both exact and partial search). Each worker thread should handle an individual query (which may contain multiple words).

- Exit gracefully **without** calling `System.exit()` when all of the building and searching operations are complete.

- You may *NOT* use any of the classes in the `java.util.concurrent` package.

Consider extending your classes from previous projects. Details regarding execution and benchmarking are below.

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following additional command-line arguments:

- `-threads num` threads where `-threads` indicates the next argument `num` is the number of threads to use. If an invalid number of threads are provided, please default to 5 threads.

  If the `-threads` flag is not provided, then assume your project should be single-threaded and should execute *exactly* as previous projects.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 2]] as well.**

## Output

The output of your inverted index and search results should be the same from the [[previous projects|Project 2]]. As before, you should **only generate output files if the necessary flags are provided**.

## Hints

Pending
