### Level Goal 

There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new

NOTE: if you have solved this level and see ‘Byebye!’ when trying to log into bandit18, this is related to the next level, bandit19

### Commands you may need to solve this level

* `cat` 
* `grep` 
* `ls`
* `diff`

***

### Method

`diff passwords.new passwords.old` 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/5bd9ef1b-4509-49dc-b23c-f9cd8128ec0a)

* `42c42` indicates that there is a change (`c`) on line 42 of each of the files 
* The first line is the new phrase 
* the `---` is separating the 2 files 
* the last phrase is what was originally in the file `passwords.old` 



### Answer 

`hga5tuuCLF6fFzUpnagiMN8ssu9LFrdg`

*** 

### Tips and Summary
* the `diff` command is a powerful tool for identifying changes between files, and it can be particularly useful in conjunction with other commands or scripts for automating comparisons or tracking changes over time.

   








