### Level Goal 

To gain access to the next level, you should use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.


### Helpful Reading 

https://en.wikipedia.org/wiki/Setuid

https://mayadevbe.me/posts/overthewire/bandit/level20/

***

### Method

**Step 1: Check who the owner of the binary is** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/418b21c7-a496-413d-aa48-ad28406a851d)

_Bandit20 is the owner and bandit19 is the group. Bandit19 can execute the binary._ 

**Step 2: Execute a command as another user**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4a84caa4-f401-471f-96af-e4e91b0cc25a)

### Answer 

`VxCazJaVykI6W36BkBU0mJTCM8rR95XT`

*** 

### Tips and Summary
* `setuid` stands for `set user identity` and it allows users to run an executables with the file system permissions of the executables owner or group, and to change behaviors in directories. 
   * `suid` is a special permission. It will replace the x of the user permission







   








