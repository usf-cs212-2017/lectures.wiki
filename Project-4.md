For this project, you will build upon your [[previous projects|Project 3]] to create a fully functional search engine. **You must fully pass the [[previous projects|Project 3]] (functionality and design) to be eligible for a grade on this project.**

This project is split into two main components: (1) a web crawler, and (2) a search engine. You must pass the web crawler functionality tests BEFORE starting on the search engine. Similarly, you must implement the search engine core features BEFORE the additional features. 

This is the **last** project for this course. There will be no design grade for this project, only a functionality grade. However, you may earn up to a 110% on this project. The grade breakdown is as follows:

| Max Points | Description |
|:----------:|:------------|
| 20/20 | [[Web Crawler Functionality|Project 4a]] |
| 20/20 | [[Search Engine Core Functionality|Project 4b]] |
| 70/60 | [[Search Engine Additional Functionality|Project 4b]] |
| **110/100** | **Project 4 Functionality Total** |

Regardless of what you implemented, you will NOT earn points for the search engine if you are not passing 100% of the web crawler tests, and will NOT earn points for additional functionality if you have not fully implemented the core functionality!

This project will be graded in your [[final code review appointment|Final Code Reviews]] during finals week.

# Web Crawler

For this project, you will extend your [[previous project|Project 3]] to support building your index from the web instead of a directory of text files. Your web crawler should be multithreaded using a work queue and should process URLs in a breadth-first manner. You should not need to change your inverted index data structure or searching code for this project.

The output requirements of this project are identical to the [[previous project|Project 3]], except everywhere you had file paths you will have absolute URLs.

## Functionality

For this project, your code must pass all of the [[previous project requirements|Project 3]] and support the following additional functionality:

<!--
- Add support to build the inverted index from a seed URL instead of a directory using a web crawler.

- Use [sockets](https://docs.oracle.com/javase/8/docs/api/java/net/Socket.html) to download webpages over HTTP when crawling. It is acceptable to read the entire web page into memory at once.

  <em>You may NOT use the [`URL`](https://docs.oracle.com/javase/8/docs/api/java/net/URL.html) class to download the HTML, but you may use this class to parse and clean URLs (see the **Relative URLs** and **Unique URLs** sections below).</em>

- ~~Process no more than 50 unique URLs (including the seed URL) total per seed. For some seeds, it is possible you will crawl fewer than 50 URLs.~~

- Convert all processed URLs to a consistent absolute form (remove fragments, convert relative URLs to absolute URLs, etc.) and do not process the same URL more than once. For example, if you already processed <http://cs.usfca.edu/~cs212/gutenberg/1228.htm> and encounter <http://cs.usfca.edu/~cs212/gutenberg/1228.htm#link2H_4_0006>, you should *not* re-process this URL and it should not count towards the total. 

  <em>The Link Parser homework assignments may be useful for this!</em>

- Use a **breadth-first** approach to crawling URLs. For example, suppose the seed URL has 49 or more URLs on the page. The first 49 URLs on the seed page (plus the seed URL itself) should be a part of the crawl. 

  *This is commonly done by keeping a queue of pending/unprocessed URLs to crawl. The seed should be the first URL added to this queue, and each unique URL found while crawling should be added to this queue. Crawling is then a matter of processing URLs from this queue until the queue is empty.*

- For each cleaned, unique URL that must be crawled:

  - Each worker thread should be responsible for parsing a single link.

  - Parse all of the URLs on the page, and add to the queue of URLs to process as appropriate. (You must do this before you remove the HTML tags.)

  - Remove any `style` and `script` segments and remove all of the HTML tags and entities.

  - Clean and parse the resulting text to populate the inverted index.
//-->

Your program should still support building your index from a directory if provided. The exact and partial search functionality should remain unchanged. You should not need to modify any of your previous classes except for `Driver` for this part of the project!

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

You must implement the following core features for a total of 20 points:

- **Search (10 points):** Display a webpage with a text box where users may enter a multi-word search query, and a button that submits the query to your search engine.

- **Results (10 points):** Your search engine should perform a partial search from an inverted index generated by your web crawler, and return an HTML page with sorted and clickable links to the search results.

You should not begin working on additional features until the core functionality is working properly.

### Additional Features

You must implement a minimum of 60 points worth of additional features. These features are broken into three categories: user tracking, database support, and extra functionality. You may choose any combination of features from these categories.

- **User Tracking:** The following features require you to use session tracking and/or cookies to store per-user information.

  - **Search History (10 points):** Store a history of all search queries entered by a user, and allow the user to view and clear that history.
  
  - **Visited Results (10 points):** Store a history of all search results visited by a user, and allow the user to view and clear that history. *Hint:* Modify the search result links to direct back to your search engine, so that you may first store that the link was visited and then redirect the user to the link selected.
  
  - **Favorite Results (10 points):** Allow a user to save favorite search results, and allow the user to view and clear those favorites. *Hint:* Add a special link to each result that saves it as a favorite, but consider how to do this in the least disruptive way for the user. 

  - **Time Stamps (5 points):** Add timestamps to each item stored per user. For example, add timestamps to the user's search history. *You are expected to implement this for all related features to earn full credit. For example, if you implement search history and visited results, timestamps should be added to BOTH features for full credit.*

  - **Private Search (5 points)**: Allow users to set an option that turns off all tracking of per-user data. *You are expected to implement this for all related features to earn full credit. For example, if you implement search history and visited results, tracking should be turned off for BOTH features for full credit.*
  
  - **Partial Search Toggle (5 points)**: Allow the user to toggle on/off partial search.
  
  - **Last Login Time (5 points)**: Track and display the last time the user logged into your search engine. If you are not implementing user accounts, track the last time the user visited your search engine instead.

- **Database Support:** The following features require you to connect your search engine to a database over JDBC.

  - **User Accounts (20 points):** Allow users to register, login, and logout of an account with your search engine. You will need to securely store usernames and passwords in a database for this feature, and use some form of session tracking to determine if a user is logged in to the search engine.
  
  - **User Data (15 points):** Store all per-user data persistently in a database instead of in cookies. *You are expected to implement this for all related features to earn full credit. For example, if you implement search history and visited results, data from BOTH should be stored in a database for full credit.*
  
  - **Page Snippets (15 points):** During a crawl, store short snippets of every webpage found in a database and display these snippets whenever that page is returned as a result.

  - **Change Password (10 points):** Allow users to change and/or reset their password.
  
  - **Logged In Users (5 points):** Track and display the last 5 users to log into your search engine.

- **Extra Functionality**: The following features allow you to customize the functionality of your search engine.

  - **New Crawl (10 points)**: Allow a user to enter a new seed URL to crawl. The results should be added to your inverted index (not replace the already existing results).

  - **Suggested Queries (10 points)**: Provide users five suggested queries based on either the latest queries made by other users -or- the most popular queries made by other users.
  
  - **Graceful Shutdown (10 points)**: Allow an administrator to trigger a *graceful* shutdown of your search engine without calling `System.exit()`. You will need to create a special servlet for this feature.

  - **StringTemplate (5 points)**: Use `StringTemplate` to generate your HTML instead of several `println()` statements. See for <http://www.cs.usfca.edu/~parrt/course/601/lectures/stringtemplate.html> more information on `StringTemplate`.

  - **Search Statistics (5 points)**: Display the total number of results along with the time it took to calculate and fetch those results.

  - **Search Brand (5 points)**: Design a search engine with a distinct brand. This includes creating a logo, and creating a distinct and consistent style for your web pages.

You may implement extra additional features for extra credit. See below for details.

### Extra Credit ###

You may implement more additional features than necessary to receive extra credit on this project. You may earn up to 10 extra credit points for implementing extra additional features.

## Input

Your `main` method must be placed in a class named `Driver`. The `Driver` class should accept the following additional command-line arguments:

- `-port num` where `-port` indicates the next argument is the port the web server should use to accept socket connections. Use `8080` as the default value if it is not provided.

The command-line flag/value pairs may be provided in any order. **Your code should support all of the command-line arguments from the [[previous projects|Project 3]] as well.**

## Output

The majority of the output for this project will be in the form of HTTP responses to a browser. Only output the inverted index or search results to a file if the necessary flags are provided.

## Testing

No tests will be provided for this project. Instead, you will demonstrate your search engine functionality to the instructor during your [[final code review appointment|Final Code Reviews]] during finals week.


