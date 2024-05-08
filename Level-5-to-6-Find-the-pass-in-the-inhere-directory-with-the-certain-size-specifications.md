### Level Goal 

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

* human-readable
* 1033 bytes in size
* not executable

### Commands you may need to solve this level

* `cd` 
* `ls` 
* `cat` 
* `file` 
* `du` 
* `find`

***

### Method

**Using the `find -size 1033c` command, the output was a subdirectory with a file that met that specification**


![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/314b541a-f713-441c-b137-0f87ce088284)

**I was then able to go into the `maybehere07` directory and then `cat <` the file and get the correct password!**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/1c48f1f1-1d9d-43ad-b767-dc62d08b5895)


### Answer 

`P4L4vucdmLnm8I7Vl7jG1ApGSfjYKqJU`

 
*** 

### Tips and Summary

I went down a bit of a rabbit hole trying to solve this one. I believed that I had to concatenate a bunch of different commands together to search through all the directories within `inhere` and then execute a command that looked for a file with certain specifications within one of the subdirectories. I was thinking that using the `file` command would be helpful since one of the specifications was that the file had to be human readable so I was thinking I would try and find the text files with that command. The `find` command will run for everything under the directory that I was in, so I did not need to use a lot of big complicated commands. 


* **A wildcard**
  - a character or a string of characters used as a placeholder to represent one or more other characters in filenames or patterns
  - such as `{}` or `*` or `[]` 

* if you are specifying the directory that you are already in you can just use `.` 
* `ls -l` is helpful because that will show the permissions of a file
* The `du` command combined with the `-b` option will show the byte size of a bile 
* the `type -f` option for the `find` command specifies that you only want to look for regular files
* `du -h` prints the size of human readable files 
* `find . -type f ! -executable` this command searches for file that are not executable 
  - you see the Boolean operator `!` which means `not` because you are looking for the files that are `not` executable
* the `-size` option for the `find` command lets you specify a size of a file that you are looking for
* if you want to specify bytes in a size of a file you are looking for you should use `c` such as `1033c`





