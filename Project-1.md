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

Pending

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

