# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Miguel Ortiz

## GitHub Repository URL
https://github.com/SoundBoyGit/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
-The original starter project, BuggyProgram.java with its three unfixed methods, the three JUnit test classes (Task1Test, Task2Test, Task3Test), README.md, reflection.md, and the project configuration files.

## What was the purpose of this commit?
-save baseline of the original code before making any changes, so each fix could be tracked as its own commit and compared against the starting version.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
-Both testGrades() and testEdges()

## What was the issue in the code?
-The "Exceeds" and "Meets" were swapped, so a score of 95 returned "Meets" instead of "Exceeds". also used > instead of >=, so scores of exactly 90 and 80 landed in the wrong category.

## What change did you make to fix it?
-I swapped the return values so 90 and above returns "Exceeds" and 80 and above returns "Meets" and changed both comparisons from > to >= so the boundary scores are included

## How did the tests help guide your fix?
-They showed expected results, including the 90 and 80 edge cases.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
-All three: testSumEvenNumbers(), testOddNumbers(), and testEmpty().

## What was the issue in the code?
-sum started at 1 instead of 0, and the loop used <= values.length, which went one past the last index and crashed.

## What change did you make to fix it?
-I set sum to start at 0 and changed <= to < in the loop condition.

## How did the tests help guide your fix?
-The empty-array test exposed the out-of-bounds crash, and the odd-numbers test expecting 0 showed sum was starting at the wrong value.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
-testSumRangeReverseOrder()

## What was the issue in the code?
-When start was larger than end, the loop condition was false from the start, so the loop never ran and returned 0.

## What change did you make to fix it?
-I added a check that swaps start and end when start is larger, so the loop always counts from the smaller number up.

## How did the tests help guide your fix?
-The normal and single-value tests passed, so the reverse-order test pinpointed that only backwards input was broken.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
-

## Which task was the most difficult? Why?
-

## How did Git help you track your progress through the debugging process?
-

## Why is it important to make small, frequent commits when debugging code?
-

## What did you learn about using JUnit tests to guide debugging?
-

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-

## Why is it useful to document your work after completing a programming task?
-