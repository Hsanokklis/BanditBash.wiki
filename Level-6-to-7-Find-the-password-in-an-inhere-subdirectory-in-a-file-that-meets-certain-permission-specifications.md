### Level Goal 

The password for the next level is stored somewhere on the server and has all of the following properties:

* owned by user bandit7
* owned by group bandit6
* 33 bytes in size

### Commands you may need to solve this level

* `cd` 
* `ls` 
* `cat` 
* `file` 
* `du` 
* `find`
* `grep`

***

### Method

`find -group bandit6 -user bandit7 -size 33c`

I used this command to find a file owned by the group `bandit6`, owned by the user `bandit7` and has the size of `33 bytes`

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/14211276-0fe8-4395-93d8-09ef0cd08c0d)

_Link used to find commands: https://www.cyberciti.biz/faq/how-do-i-find-all-the-files-owned-by-a-particular-user-or-group/_

I then looked through all the files that matched the description of my command until I found one with a name that looked correct, and then I did `cat` of the path and it worked. 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/80e7738b-b969-44c6-a2ed-00fe8b60831c)


![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/12f21615-9a14-4ff8-b2cc-a5c32bbcd30d)


### Answer 

`z7WtoNQU2XfjmMtWA8u5rN4vzqu4v99S`

 
*** 

### Tips and Summary

* The `.profile` file is not a fun easter egg it in in fact a default file for Linux systems that is used to define environment variables, user configs and execute commands when a user logs in. 
* `-user` command lets you search for files owned by a certain user
* `-group` command lets you search for files owned by a certain group



