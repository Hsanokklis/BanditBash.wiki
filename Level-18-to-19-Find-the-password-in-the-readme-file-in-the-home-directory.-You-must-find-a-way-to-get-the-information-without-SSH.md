### Level Goal 

The password for the next level is stored in a file readme in the homedirectory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

### Commands you may need to solve this level

* `cat` 
* `ls`
* `ssh`

### Helpful Reading 

https://mayadevbe.me/posts/overthewire/bandit/level19/

***

### Method
 
![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/21e882e7-16c5-487b-984c-6b5a64e75993)

_Since we cannot log in with SSH, we simply don't. We can remote execute commands to the SSH expression!_ 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/99aacc0e-02cc-43d5-8cd0-d83832a849d6)


### Answer 

`awhqfNnAbc1naukrpqDYcF95h7HoMTrC`

*** 

### Tips and Summary
* `bashrc.` is a file that is run every time a terminal is loaded. 
   * This means it is also run when logging in through SSH because this also loads a terminal.

* SSH does not just allows us to log into a machine remotely, but it also allows remote execution of commands by adding the commands after the common SSH expression. 






   








