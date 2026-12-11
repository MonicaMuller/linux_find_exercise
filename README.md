<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Find

In this exercise, I used the `find` command to locate and count files based on filename patterns, capitalization, file type, size, and modification timestamps, while combining search criteria and using pipelines to process the results.

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## Commands, Options, and Shell Operators

### Commands & Options

- `find` — Searches a directory hierarchy for files and directories that match specified criteria.
  - `-type f` — Restricts search results to regular files.
  - `-name` — Performs a case-sensitive filename search using a specified pattern.
  - `-iname` — Performs a case-insensitive filename search using a specified pattern.
  - `-empty` — Matches empty files and directories.
  - `-size` — Matches files based on their size.
    - `+` — Matches sizes greater than the specified value.
    - `k` — Specifies size in units of kilobytes.
  - `-newer <filename>` — Matches files with a modification timestamp more recent than that of the specified reference file.
- `wc` — Counts lines, words, and bytes.
  - `-l` — Displays the line count.
- `man` — Displays the manual page for a command.

### Filename Patterns

- `*` — Matches zero or more characters.
- `[ ]` — Matches exactly one character from the specified set.
  - `[13579]` — Matches any one of the specified odd digits.

### Shell Operators

- `|` — Passes the standard output (stdout) of one command to the standard input (stdin) of the next command, forming a pipeline.

## The Exercise

Welcome detective! The `Cases` folder contains a couple of thousand case files, both open and closed. Please use the `find` command to assist you in the following tasks:

1. Using `find` (and another command), count the number of case files that include "closed", in lowercase, in their name. You should find **980** cases.
2. Oh no, one of our new detectives labels his cases using "CLOSED" in all caps. Find the 3 cases that have "CLOSED" in their name.
3. Get a total count of all closed cases that include "closed" in their name, uppercase or lowercase. You should get a count of 983!
4. Get a count for the total number of **open** cases with odd-numbered case numbers (find the open cases that have a 1,3,5,7, or 9 as the last digit in their case number). You should get 519 cases.
5. Find the three empty cases.
6. Most of these files are quite small, but there are 3 pretty large case files. Find the three files that are larger than 20k in size.
7. Find the one case file that is larger than 150k and is closed.
8. No one has touched these case files in years, or at least no one should have touched these files, but sadly some corrupt detective recently tampered with one of the files. Sometime today, he changed a single case from "closed" to "open" to spite an enemy of his. Find the one case that has been modified more recently than the `yesterday.txt` file. Watch the exercise intro video if you're confused! You may need to read the man pages to find the correct command.

## What I Did

**1. Using `find` (and another command), count the number of case files that include "closed", in lowercase, in their name. You should find *980* cases.**
<p>
<img src="https://i.imgur.com/lm1je3P.png" height="100%" width="100%"/>
</p>

I used `find -type f -name "*closed*" | wc -l` to count the number of case files containing the lowercase word `closed` in their filenames. The `-type f` option restricted the search to regular files, while `-name` performed a case-sensitive search using wildcards to match filenames containing `closed` anywhere in the name. I then used the pipe operator (`|`) to pass the search results to `wc -l`, which counted the resulting lines. The output confirmed that 980 files matched the search criteria.

<br />
<br />

**2. Oh no, one of our new detectives labels his cases using "CLOSED" in all caps. Find the 3 cases that have "CLOSED" in their name.**
<p>
<img src="https://i.imgur.com/6bK5NVG.png" height="100%" width="100%"/>
</p>

I used `find -type f -name "*CLOSED*"` to locate regular files containing the uppercase word `CLOSED` anywhere in their filenames. Since the `-name` option performs a case-sensitive search, only filenames containing the uppercase version of the word were matched. The output displayed all three matching case files.

<br />
<br />

**3. Get a total count of all closed cases that include "closed" in their name, uppercase or lowercase. You should get a count of 983!**
<p>
<img src="https://i.imgur.com/ozjYz3o.png" height="100%" width="100%"/>
</p>

I used `find -type f -iname "*closed*" | wc -l` to count all closed case files regardless of capitalization. Unlike the `-name` option used in the previous two tasks, `-iname` performs a case-insensitive search, allowing me to match filenames containing both `closed` and `CLOSED`. I then piped the search results to `wc -l`, which returned a total of 983 matching files.

<br />
<br />

**4. Get a count for the total number of *open* cases with odd-numbered case numbers (find the open cases that have a 1,3,5,7, or 9 as the last digit in their case number). You should get 519 cases.**
<p>
<img src="https://i.imgur.com/cvnalGp.png" height="100%" width="100%"/>
</p>

I used `find -type f -iname "*[13579]_open*" | wc -l` to count all open cases with odd-numbered case numbers. The bracket expression `[13579]` matches any one of the specified odd digits, while the surrounding pattern ensures that the digit appears immediately before `_open` in the filename. The `-iname` option made the search case-insensitive. I then piped the search results to `wc -l`, which returned a total of 519 matching files.

<br />
<br />

**5. Find the three empty cases.**
<p>
<img src="https://i.imgur.com/SmYttf5.png" height="100%" width="100%"/>
</p>

I used `find -type f -empty` to locate all empty case files. The `-type f` option restricted the search to regular files, while `-empty` matched files containing zero bytes of data. The output displayed all three empty case files.

<br />
<br />

**6. Most of these files are quite small, but there are 3 pretty large case files. Find the three files that are larger than 20k in size.**
<p>
<img src="https://i.imgur.com/p6PNKAo.png" height="100%" width="100%"/>
</p>

I used `find -type f -size +20k` to locate regular files larger than 20 KB. The `-size` option filters files based on their size, the `+` indicates that the size must exceed the specified value, and `k` represents kilobytes. The output displayed all three case files that met the search criteria.

<br />
<br />

**7. Find the one case file that is larger than 150k and is closed.**
<p>
<img src="https://i.imgur.com/M3xKoxB.png" height="100%" width="100%"/>
</p>

I used `find -type f -size +150k -iname "*closed*"` to locate a closed case file larger than 150 KB. By combining multiple search criteria within a single command, I restricted the results to regular files that exceeded the specified size **and** contained `closed` in their filenames, regardless of capitalization. The output returned `case_1503_closed.txt`, confirming that only one file met all three search criteria.

<br />
<br />

**8. No one has touched these case files in years, or at least no one should have touched these files, but sadly some corrupt detective recently tampered with one of the files. Sometime today, he changed a single case from "closed" to "open" to spite an enemy of his. Find the one case that has been modified more recently than the `yesterday.txt` file. Watch the exercise intro video if you're confused! You may need to read the man pages to find the correct command.**
<p>
<img src="https://i.imgur.com/HtUSJSv.png" height="100%" width="100%"/>
</p>

I first used `man find` to consult the manual page, where I learned that the `-newer` option compares modification timestamps against those of a reference file. I then used `find -type f -newer yesterday.txt` to locate regular files that had been modified more recently than `yesterday.txt`. The search returned only `case_2307_open.txt`, identifying it as the case file that had been tampered with in the exercise.

<br />
<br />

✨ I really enjoyed this exercise, especially the detective-themed scenario, which made learning the `find` command more engaging. It was interesting to discover how specific I could make my searches by combining different criteria, such as filename patterns, file sizes, and modification timestamps. I can see how useful this command will be when troubleshooting and working with large numbers of files in Linux.
