For this project, you will build upon your [[previous projects|Project 3]] to create a fully functional search engine. **You must fully pass the [[previous projects|Project 3]] (functionality and design) to be eligible for a grade on this project.**

This project is split into two main components: (1) a web crawler, and (2) a search engine. You must pass the web crawler functionality tests BEFORE starting on the search engine. Similarly, you must implement the search engine core features BEFORE the additional features. 

This is the **last** project for this course. There will be no design grade for this project, only a functionality grade. However, you may earn up to a 110% on this project. The grade breakdown is as follows:

| Max Points | Description |
|:----------:|:------------|
| 25/25 | Web Crawler Functionality |
| 25/25 | Search Engine Core Functionality |
| 60/50 | Search Engine Additional Functionality |
| **110/100** | **Project 4 Functionality Total** |

Regardless of what you implemented, you will NOT earn points for the search engine if you are not passing 100% of the web crawler tests, and will NOT earn points for additional functionality if you have not fully implemented the core functionality!

This project will be graded in your [[final code review appointment|Final Code Reviews]] during finals week.

# Web Crawler

Pending

## Functionality

Pending

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following additional command-line arguments:

- `-url seed` where `-url` indicates the next argument `seed` is the seed URL your web crawler should initially crawl to build the inverted index.

- `-limit total` where `-limit` indicates the next argument `total` is the total number of URLs to crawl (including the seed URL) when building the index. Use `50` as the default value if this flag is not properly provided.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 3]] as well.**

## Output

The output of your inverted index should be the same from the [[previous project|Project 3]]. However, you should only generate output files if the necessary flags are provided.

# Search Engine

For this project, you will create a customizable search engine that builds off all your previous projects. This project will use multithreading, an inverted index, servlets, sockets, cookies, Jetty, HTTP, and HTML.

**:warning: You must pass 100% of the web crawler tests to be eligible for these points.**

## Functionality

The functionality for this project is broken into 2 parts: core functionality and additional features. You must complete the core functionality *before* attempting additional features.

### Core Features

Pending

### Additional Features

Pending

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following additional command-line arguments:

- `-port num` where `-port` indicates the next argument is the port the web server should use to accept socket connections. Use `8080` as the default value if it is not provided.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 3]] as well.**

## Output

The majority of the output for this project will be in the form of HTTP responses to a browser. Only output the inverted index or search results to a file if the necessary flags are provided.

## Testing

No tests will be provided for this project. Instead, you will demonstrate your search engine functionality to the instructor during your [[final code review appointment|Final Code Reviews]] during finals week.


