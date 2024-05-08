### Level Goal 

The password for the next level is stored in the only human-readable file in the inhere directory. Tip: if your terminal is messed up, try the “reset” command.

### Commands you may need to solve this level

* `cd` 
* `ls` 
* `cat` 
* `file` 
* `du` 
* `find`

***

### Method

**1. I tried using the `file` command to view the file types for each of the 9 files, but this didn't work** 

* I noticed that the shell was confused because the files were all starting with `-f` so I believe it was reading that as an option for the file command, but since that's an invalid option for that command it was angry. 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/b15112e8-76d7-48dd-b4bd-03fa3e9886ce)

**2. I used this command from ChatGPT `find /path/to/search -type f -exec file {} \; | grep "text"`, complicated but can easily be cut down to get the same result.** 

Essentially this command uses the 'find' command to to look for files with a certain criteria. 

`'/path/to/search'` was not needed because I was already in the 'inhere' directory and I wanted to find a file within that directory 

`- type f` is a `find` command option that indicates your search should only be looking for regular files as opposed to directories or links 

`-exec file {} \;` indicates that you are executing the `file` command for each file in the directory. 
  - the `{}` is a place holder saying that it will be replaced by the file as the command iterates through all the files
  - the `\` indicates the end of the command 

 `| grep "text"` indicates that the results of the executed command will be filtered by files only containing text.  


![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4403ab7d-4c0d-48ac-96d7-a6e24058af31)

**3. I didn't specifically need to filter the files by text, so I got rid of the `grep` command and was able to just see the files listed with their types.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/297bd88f-4f86-4971-9775-4e52aacfa5f8)

**4. To narrow the command down even more I didn't need to specify that the command needed to filter by regular files with `type -f` so I got rid of that.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/8ee0f0e2-d7c8-4aea-af85-c8876e45192e)

**5. Based on knowledge I already knew, I could have `cat <` all the files and found the readable file this way, but it would have been just a plug and chug task.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/f6ff092c-49e5-4d0b-9a4d-ab1993ae2cd2)


 
![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/8f912033-6c05-4f77-8d80-f77f74731cda)


### Answer 

`lrIWWI6bB37kxfiCQZqUdOIYfr6eEeqR`

 
*** 

### Tips and Summary
* the `type` command is used for displaying information about commands (not files) 
* `file -exec file {} \;` 
  - This command executes the `file` command on each item within the current directory ie the `{}` are a place holder that will be replaced by the file as the command iterated through the files. 
  - the `\` indicates the end of the command
* the `find` command can be used to find files based on various criteria 
* `type -f` is a `find` command option that indicates that you just want to look for regular files (not directories or others) 





