### Level Goal: 

The goal of this level is for you to log into the game using SSH. The host to which you need to connect is bandit.labs.overthewire.org, on port 2220. The username is bandit0 and the password is bandit0. Once logged in, go to the [Level 1](https://overthewire.org/wargames/bandit/bandit1.html) page to find out how to beat Level 1.

### Commands you may need to solve this level

`SSH`

### Helpful Readings 

* https://en.wikipedia.org/wiki/Secure_Shell
* https://www.wikihow.com/Use-SSH

*** 

### Answer: 

**If I was doing the SSH on a linux command line this would be the command I would use:** 

`ssh bandit0@bandit.labsoverthewire.org -p 2220`

**Since I have a windows computer, I downloaded PuTTY to SSH to the game, since Windows does not come with SSH installed by default unlike Linux and MAC**

_Here is the PuTTY configuration for the SSH_ 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/dc12c431-6590-47aa-8fa7-23d0f934ef20)


![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/60bd710b-79c2-428d-bbbe-886288d881c1)

_The successful SSH to the bandit game!_ 




### Tips and Summary

* SSH is port 22 by default, so if any other port is given for an SSH then its not the default port

