## Exam Format

The exam will take the entire class time of 65 minutes. The questions may consist of multiple choice (radio buttons), multiple answer (checkboxes), fill in the blank (text box), short answer (essay box), and short code snippets (essay box). The exam must be taken on the lab computers and will be conducted in Canvas. The exam is closed-book closed-note with these exceptions:

1. You may reference the [CS 212 Documentation Portal](http://cs.usfca.edu/~cs212/docs/) on the lab computers. This includes the Java 8 API, Jetty API, Servlet API, Log4j2 API, and the  MySQL 5.5 Reference Guide.

    :warning: *The exam and the portal website above are the only websites you may have open. You may not browse to any other page. Examples of what is not allowed include: the official Java tutorials, code examples on Github or StackOverflow, lecture slides, YouTube videos, or the old quizzes on Canvas. This is not an exhaustive list. Any website not explicitly authorized should be considered unauthorized.*

2. You may ask the instructor for clarification on an exam question.

    :warning: *You may not copy from or consult with your fellow classmates (or anyone other than the instructor) during the exam. This includes copying from another student's computer monitor. Make sure you adjust your monitor when you arrive so it is not visible to others.*

3. You may ask the instructor for a 1 blank page to use as scratch paper at the start of class. You will be asked to place your name on the page and return it at the end of the exam.

    :warning: *You may not bring your own paper. You must turn in your scratch paper at the end of class even if it is still blank.*

:rotating_light: **There is a 0 tolerance cheating policy: any use of unauthorized materials will immediately result in a 0 on the exam.** As stated in the syllabus, honor code violations may also result in an immediate F for the entire course.

This includes using your laptop or phone, opening any other program other than a browser on the lab computers, opening any other webpages other than Canvas or the Java 8 API, or opening any other pages in Canvas other than the exam.

:information_source: *Canvas may assign your exam a grade based on the questions that can be automatically graded—not including any essay-style questions. Those questions will be graded manually, and your score will be adjusted after that process is complete.* 

## Exam Retake

You will have an opportunity to retake the exam during the next class period. You will be able to earn back a percentage of points that you missed on your original attempt. The exact percentage is determined by the exam average.

You must be in-class for the retake. The retake format is the same as before, except that you can also consult the instructor for hints. The instructor will also go through hints for difficult questions on the board during the retake process.

:star: **New:** You will retake the ENTIRE exam (not just the questions you got wrong). Your final exam score will be based on the difference between your second and first attempt. If you do worse during your second attempt, then your first score will be used instead (i.e. you will not lose points).

## Exam Topics

The exam will cover topics on all of the lecture slides, homework assignments, quizzes, and additional resources covered since the first exam. The lectures covered so far include:

- [[Unit Testing]]
- [[Logging]]
- [[Multithreading]]
- [[Sockets]]
- [[Servlets]]
- [[Sessions]]
- [[SQL]]

The assignments covered so far include:

- [Log4j Setup](https://classroom.github.com/assignment-invitations/d90949387d329e395eb8ff511c670766)
- [Read Write Lock](https://classroom.github.com/assignment-invitations/779c0acd914d126649bb70d0fab92009)
- [Prime Finder](https://classroom.github.com/assignment-invitations/83c74e8941ef713ceff4c35f809626a5)
- [Link Parser](https://classroom.github.com/assignment-invitations/e2224ee7af2264150b7a13465e1e4ddc)

The quizzes covered so far include:

| Quiz Name | Original | Practice |
|:----------|:--------:|:--------:|
| Debugging | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652986) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311443) |
| Multithreading: Thread Basics | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652990) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311444) |
| Multithreading: Synchronization | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652974) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311446) |
| Multithreading: Work Queue | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652983) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311442) |
| Web: Basics | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652987) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311441) |
| Web: HTTP | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652976) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311448) |
| Web: Jetty | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652977) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311440) |
| SQL: Grouping | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652975) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311447) |
| SQL: Joins | [Link](https://usfca.instructure.com/courses/1566054/assignments/6652973) | [Link](https://usfca.instructure.com/courses/1566054/quizzes/2311445) |

Only **Unit Testing** (not the other software testing slides) will be covered on the exam.

## Example Topics


The following are some example topics that you may want to make sure you understand. This is a non-comprehensive list. Some of these topics may not appear on the exam and some topics not covered here may appear on the exam.

- You should understand how to use assertions in Java using the `assert` keyword, and where it is (or is not) appropriate to use.

- You should understand how to configure and use **Log4j2** for logging and debugging. If given a configuration file, you should be able to determine where log messages will go (file or console), which level log messages will be output (all, info, debug, etc.), and in what format.

- You should understand the pros and cons to multithreading, and when to use multithreading.

- You should understand the different **states of a thread**, and how methods such as `start()`, `join()`, `wait()`, and `notifyAll()` affect a thread's state.

- You should understand how to use the `synchronized` keyword, and how the object used for the lock affects the number of threads that may enter a code block.

- You should understand how to use a **custom read/write lock** instead of the `synchronized` keyword to protect access to shared data.

- ~~You should understand how to use the `volatile` keyword and when it is (or is not) appropriate to use.~~

- You should understand how to use a **thread pool** and **work queue**, and how they work.

- You should understand how to create and use **worker threads** (using the `Runnable` interface or `Thread` class) versus how to create and use **work** (or tasks, `Runnable` objects) to be used with a work queue.

- You should understand basics about the **Internet** versus the **Web**.

- You should understand how to create and use basic **sockets** to connect to a server.

- You should understand how to create basic **HTTP** requests.

- You should understand and be able to create basic **HTML**.

- You should understand the difference between **static and dynamic web pages**.

- You should understand the basic client-server architecture used by Jetty and servlets.

- You should understand how to create dynamic web pages using **Jetty** and **servlets**.

- You should understand how to create, use, and modify **cookies** using Jetty.

- You should understand the benefits of **relational databases**.

- You should understand how to create and use statements in the [Data Definition Language (DDL)](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#sql-syntax-data-definition) of SQL. This includes the `CREATE`, `ALTER`, and `DROP` statements.

- You should understand how to create and use different [types of columns](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/data-types.html) in SQL. This includes the `INTEGER`, `TINYINT`, `SMALLINT`, `BIGINT`, `NUMERIC`, `FLOAT`, `DOUBLE`, `CHAR`, `VARCHAR`, `ENUM`, `DATE`, `DATETIME`, and `TIMESTAMP` types. 

- You should understand how to use the `PRIMARY KEY`, [`FOREIGN KEY`](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#create-table-foreign-keys), `UNIQUE`, `DEFAULT`, `NOT NULL`, and `AUTO_INCREMENT` keywords when [creating columns and tables](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#create-table) in SQL.

- You should understand how to create and use statements in the [Data Manipulation Language (DML)](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#sql-syntax-data-manipulation) of SQL. This includes the `SELECT`, `INSERT`, `UPDATE`, and `DELETE` statements.

- You should understand how to use different types of [`JOIN` statements](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#join) to combine results from multiple related tables in SQL. This includes `INNER JOIN`, `NATURAL JOIN`, `LEFT OUTER JOIN`, `RIGHT OUTER JOIN`, `NATURAL LEFT OUTER JOIN`, and `NATURAL RIGHT OUTER JOIN`.

- You should understand how to sort results using the `ORDER BY` clause in a [`SELECT` statement](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#select).

- You should understand how to combine columns using the `CONCAT()` function and give columns aliases using the `AS` clause in a [`SELECT` statement](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#select).

- You should understand how to combine rows using the `GROUP BY` clause (and [aggregate functions](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/functions.html#group-by-functions-and-modifiers)) in [`SELECT` statement](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#select).

- You should understand how to filter results using the `WHERE` clause in a [`SELECT` statement](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#select).

- You should understand how to use [aggregate functions](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/functions.html#group-by-functions-and-modifiers) like `GROUP_CONCAT()`, `COUNT()`, `AVG()`, and `SUM()` in a [`SELECT` statement](http://cs.usfca.edu/~cs212/docs/refman-5.5-en.html-chapter/sql-syntax.html#select).