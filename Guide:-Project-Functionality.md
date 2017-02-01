Each project grade is split into two components: functionality and design. This guide details the process for testing the functionality of your projects.

Testing Locally
-------------------------------------------------

Several JUnit tests are provided in the `project-tests` repository (or the `Project Tests` Eclipse project) to test the functionality of your code. These tests only examine the final output of your code---you are still responsible for writing your own test code while developing and debugging your project.

### Using JUnit

Make sure you have already followed the [[Project Setup|Guides: Project Setup]] guide and have both the `Project` and `Project Tests` projects in Eclipse, and that both of these Eclipse projects are open.

  1. Open the `src` directory in the `Project Tests` folder.

  2. Open the appropriate test class and run the JUnit tests.

    :bulb: *While developing, focus on only 1 test at a time. For example, when working on [[Project 1]] for the first time, focus only on the `IndexTest.OutputTest.test01Hello()` test at first. Once that passes, consider running all of the `IndexTest.OutputTest` tests. Only after you pass those should you worry about running the entire `IndexTest` test class or the `Project1Test.java` test suite.*

  3. If a test fails, you can usually find the output produced by your code in the `Project Tests` project in the `out` subdirectory. You may have to right-click the project and select "Refresh" for the files to become visible.

    :bulb: *To save space, the tests automatically delete your output files if they match the expected output. Only output files for failing tests will be kept.*

You can also add your own JUnit test code, but you are advised to place these in your `Project` Eclipse project, and not the `Project Tests` project. You do not have access to commit and push to the test project repository!

### Using Run Configurations

It is possible to run `Driver.java` directly with your own command-line arguments using "Run Configurations" in Eclipse. The tricky part is getting the paths right, since the test files are not in the same project as your code.

On a Mac or Linux system, assuming the `Project` and `Project Tests` Eclipse projects are in the same parent folder, you can add the following command-line arguments:

```
-path "../Project Tests/html/simple/hello.html" -index hello.json
```

The quotation marks are *very* important since there is a space in the path. This *should* generate a file `hello.json` in your `Project` Eclipse project (right-click and select "Refresh" if you do not see the file at first).

On a Windows system, the path separators `/` should be `\` instead.

<details>
<summary><b>View Screenshots</b></summary>
<img src="https://usf-cs212-2017.github.io/lectures/project-runconfig-main.png"><br/>
<img src="https://usf-cs212-2017.github.io/lectures/project-runconfig-args.png">
</details>

Testing Remotely
-------------------------------------------------

You must test your code remotely before you can earn credit for the functionality of your project and before you can sign up for a code review appointment. This is a two part process: first you must create a release, and second you must run the `project` script on the CS Lab computers.

### Creating Releases

You must [create a new release](https://help.github.com/articles/creating-releases/) of your project before you can test your code remotely. When creating releases, name your release `v#.#.#` where the first `#` is the project number (`1`, `2`, `3`, or `4`), the second `#` is the number of code reviews you've had, and the last `#` is the number of releases you have created since the last code review.

<details>
<summary><b>View Examples</b></summary>
Your first release should be `v1.0.0` because it is for project 1, you have not had any code reviews yet, and you have not had any releases yet. If your code does not pass the tests remotely, then you have to fix your code and re-release your project as `v1.0.1` since you now have 1 prior release. After your first code review, the next release will be `v1.1.0`. The release `v2.3.4` means this release is for project 2, you have had 3 code reviews so far, and this is the 4th release since your last code review.
</details>

<p>:bulb: *There is no need to delete a release if you get the name wrong. Instead, [edit the release](https://help.github.com/articles/editing-and-deleting-releases/) to have the correct name.*

:warning: *All releases should have the "This is a pre-release" option checked unless otherwise instructed by the professor. (Your final release for each project will NOT have this option checked.)*

### Project Script

Now that you have created a release, you can run the `project` script remotely on the CS Lab computers. First, you need to [[connect remotely|Guides: Using CS Lab Computers#remote-access]] to one of the CS Lab computers. The `project` script will NOT run properly on `stargate.cs.usfca.edu`!

Then, you can run the script as follows:

```
/home/public/cs212/project GitHubUserName v#.#.#
```

Replace `GitHubUserName` with your GitHub username (not your USF/CS username), and `v#.#.#` with your release number. The script will output which tests you passed or failed. If all of the tests passed, you are ready for project verification and code review! If not, you can view a detailed report of what went wrong in your home directory.

<details>
<summary><b>View Example</b></summary>
Running the command `project sjengle v1.0.0` will fetch the `v1.0.0` release from the `project-sjengle` repository, and run the `Project1Test.java` test suite. It will generate a report file located at `~/cs212-sjengle-project-v1.0.0.txt` with the test results.
</details>

Project Verification
-------------------------------------------------

To earn credit for project functionality, you must successfully complete the following project verification process:

  1. Make sure you have a properly named release and have already tested that release remotely (see the "[Testing Remotely](#testing-remotely)" section).

  2. [Create an issue in GitHub](https://guides.github.com/features/issues/) titled `Project v# Verification` where `v#` is the release number to verify. You can leave the body blank. Assign the issue to our TA, Gordon Li (`@gordongli` on GitHub), and to the `Project #` milestone where `#` is the project number (either `1`, `2`, `3`, or `4`).

  5. *New:* GitHub introduced a new "[Projects](https://help.github.com/articles/about-projects/)" feature that we are going to try out in class. Add this issue to the appropriate GitHub project as follows:

    a. Click on the "Projects" tab. If you do not yet have a GitHub project named `Project #` where `#` is the project number, create one. Add two columns titled `Verification` and `Code Review`.

    b. Click on the "Add Card" and located the issue you just created. Drag it to the `Verification` column.

The TA will remotely test your project. If everything passes *and* you created the issue correctly, he will update your grade on Canvas and enter instructions on how to sign up for a code review appointment. Otherwise, you will be asked to fix the issues and resubmit.

### Changes Before Code Review

Consider cleaning up your code in preparation of code review. This includes making sure your code is properly formatted and your variable/member, function/method, and class names follow the naming conventions ([1](http://www.oracle.com/technetwork/java/index-135089.html),[2](https://google.github.io/styleguide/javaguide.html)), as well as making sure all classes and methods have Javadoc comments ([1](http://www.oracle.com/technetwork/articles/java/index-137868.html)). 

However, if you clean up your code *after* making a release, please make a new release before your code review appointment. **If you made significant changes (changes to the functionality), please re-request verification.** 

## Functionality Grading

After the first time you successfully complete the verification process, the TA will update your functionality grade in Canvas. This grade will be based on the date you created the issue that passed verification. If the issue date is before the checkpoint deadline, you will earn between 100% to 105% (depending on how early). If the issue date is after the checkpoint deadline, your grade will be deducted 10% (up to a maximum of 30%) per week.

The *tentative* functionality checkpoint grade schedule is as follows:

| Project       | 105%  | 100%      | 90%   | 80%   | 70%   | 0% (Cutoff) |
|:--------------|:-----:|:---------:|:-----:|:-----:|:-----:|:------------|
| [[Project 1]] | 02/13 | **02/20** | 02/27 | 03/06 | 03/13 | *After* 04/10&#42; |
| [[Project 2]] | 03/13 | **03/20** | 03/27 | 04/03 | 04/10 | *After* 04/10&#42; |
| [[Project 3]] | 04/10 | **04/17** | 04/24 | 05/01 | 05/08 | *After* 05/15&#42;&#42; |
| [[Project 4]] | 05/08 | **05/15** | N/A   | N/A   | N/A   | *After* 05/15&#42;&#42; |

For example, if you create an issue that passes verification for project 1 on 02/12, then you will earn 105% for functionality. If your issue date is 02/14, then you will earn 100% for functionality. If your issue date is 02/21, then you will earn 90% for functionality. If you do not pass functionality by 04/10, then you failed to meet one of the pass requirements for the course. In that case, you will receive an F letter grade for the entire course regardless of your current percentage grades.

<sub>&#42; Both projects 1 and 2 are subject to the [[project cutoff deadline|Syllabus#project-cutoff]].   
&#42;&#42; The final project requirements are due during your [[final code review|Guide: Final Code Review]].</sub>
