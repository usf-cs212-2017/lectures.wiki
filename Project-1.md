# Inverted Index

For this project, you will write a Java program that processes all HTML files in a directory and its subdirectories, cleans and parses the HTML into words, and builds an inverted index to store the mapping from words to the documents and position within those documents where those words were found.

For example, suppose we have the following mapping stored in our inverted index:

```
{
	"capybara": {
		"input/mammals.html": [
			11
		]
	},
	"platypus": {
		"input/mammals.html": [
			3,
			8
		],
		"input/dangerous/venomous.html": [
			2
		]
	}
}
```

This indicates that the word `capybara` is found in the file `input/mammals.html` in position 11. The word `platypus` is found in two files, `input/mammals.html` and `input/dangerous/venomous.html`. In the file `input/mammals.html`, the word `platypus` appears twice in positions `3` and `8`. In file `input/dangerous/venomous.html`, the word `platypus` is in position `2` in the file.

## Functionality

Pending

The functionality of your project will be evaluated with the `Project1Test.java` suite of JUnit tests. Please see the [[Projects]] page for more details.

## Design

The design of your project will be evaluated with one-on-one code reviews. Please see the [[Projects]] page for more details.

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following command-line arguments:

  - `-path path` where the flag `-path` indicates the next argument is a path to either a single HTML file or a directory of HTML files that must be processed and added to the inverted index

  - `-index path` where the flag `-index` is an *optional* flag that indicates the next argument is the path tto use for the inverted index output file. If the `path` argument is not provided, use `index.json` as the default output path. If the `-index` flag is not provided, <strong>do not produce an output file</strong>.

The command-line flag/value pairs may be provided in any order.

## Examples

The following are a few examples (non-comprehensive) to illustrate the usage of the command-line arguments. Consider the following example:

```
java Driver -path input/html/simple/hello.html
            -index index-path-hello.json
```

The above arguments indicate that `Driver` should build an inverted index from the single `hello.html` file in the `input/html/simple` subdirectory of the current working directory, and output the inverted index as JSON to the `index-path-hello.json` file in the current working directory.

```
java Driver -path input/html/simple -index
```

The above arguments indicate that `Driver` should build an inverted index from all of the HTML files found in the `input/html/simple` subdirectory of the current working directory, and output the inverted index as JSON to the default path `index.json` in the current working directory.

```
java Driver -path input/html/simple
```

The above arguments indicate that `Driver` should build an inverted index from all of the HTML files found in the `input/html/simple` subdirectory of the current working directory, but it should **NOT** produce an output file. It must still build the inverted index however! (This will be useful in the future when we add the ability to search.) 

## Output

The output of your program should be a file that contains the contents of your inverted index in alphabetically sorted order as a nested JSON object using a "pretty" format using tab characters for indentation. For example:

```
{
	"capybara": {
		"input/mammals.html": [
			11
		]
	},
	"platypus": {
		"input/mammals.html": [
			3,
			8
		],
		"input/dangerous/venomous.html": [
			2
		]
	}
}
```

According to the [JSON standard](http://json.org/), numbers like integers should never be quoted. Any string or object key, however, should always be surrounded by `"` quotes. Objects (similar to maps) should use curly braces `{` and `}` and arrays should use square brackets `[` and `]`.

Each path should be a normalized relative path. Make sure there are no trailing commas after the last element. See the JSON files in the project tests `expected` directory for more examples.

<table><tr><td>
:bulb: <em>The project tests account for different path separators (forward slash <code>/</code> for Linux/Mac systems, and backward slash <code>\</code> for Windows systems). Your code does <strong>not</strong> have to convert between the two!</em>
</td></tr></table>

## Hints

Pending

