## Welcome to my Bandit Bash Wiki! 

https://overthewire.org/wargames/bandit/

Bandit
The Bandit wargame is aimed at absolute beginners. It will teach the basics needed to be able to play other wargames. If you notice something essential is missing or have ideas for new levels, please let us know!

Note for beginners
This game, like most other games, is organised in levels. You start at Level 0 and try to “beat” or “finish” it. Finishing a level results in information on how to start the next level. The pages on this website for “Level <X>” contain information on how to start level X from the previous level. E.g. The page for [Level 1](https://overthewire.org/wargames/bandit/bandit1.html) has information on how to gain access from [Level 0](https://overthewire.org/wargames/bandit/bandit0.html) to [Level 1](https://overthewire.org/wargames/bandit/bandit1.html). All levels in this game have a page on this website, and they are all linked to from the sidemenu on the left of this page.

You will encounter many situations in which you have no idea what you are supposed to do. Don’t panic! Don’t give up! The purpose of this game is for you to learn the basics. Part of learning the basics, is reading a lot of new information. If you’ve never used the command line before, a good first read is this [introduction to user commands](https://man7.org/linux/man-pages/man1/intro.1.html).

There are several things you can try when you are unsure how to continue:

First, if you know a command, but don’t know how to use it, try the manual ([man page](https://en.wikipedia.org/wiki/Man_page)) by entering man <command>. For example, man ls to learn about the “ls” command. The “man” command also has a manual, try it! When using man, press q to quit (you can also use / and n and N to search).
Second, if there is no man page, the command might be a shell built-in. In that case use the “help <X>” command. E.g. help cd
Also, your favorite search-engine is your friend. Learn how to use it! I recommend [Google](https://www.google.com/).
Lastly, if you are still stuck, you can [join us via chat](https://overthewire.org/information/chat.html)
You’re ready to start! Begin with [Level 0](https://overthewire.org/wargames/bandit/bandit0.html), linked at the left of this page. Good luck!

Note for VMs: You may fail to connect to overthewire.org via SSH with a “broken pipe error” when the network adapter for the VM is configured to use NAT mode. Adding the setting IPQoS throughput to /etc/ssh/ssh_config should resolve the issue. If this does not solve your issue, the only option then is to change the adapter to Bridged mode.

***

### [[Level 0 - SSH to the game]]

### [[Level 0 to 1   Find the password for Level one]]

### [[Level 1 to 2 Find the password for the next level in the file (-)]]

### [[Level 2 to 3 Find the password in spaces in this file name]]

### [[Level 3 to 4 Find the password in the inhere directory]]

### [[Level 4 to 5 Find the password in the only human readable file in the inhere directory]]

### [[Level 5 to 6 Find the pass in the inhere directory with the certain size specifications]]

### [[Level 6 to 7 Find the password in an inhere subdirectory in a file that meets certain permission specifications]]

### [[Level 7 to 8 Find the password in the data.txt file next to the word millionth]]

### [[Level 8 to 9 Find the password in the data.txt file with the only line of text that occurs only once]] 

### [[Level 9 to 10 Find the password in the data.txt file that is a human-readable strings, preceded by several ‘=’ characters]]

### [[Level 10 to 11 Find the password in the data.txt file which contains base64 encoded data]] 

### [[Level 11 to 12 Find the password in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions]] 

### [[Level 12 to 13 Find the file in data.txt which is a hexdump of a file that has been repeatedly compressed.]]

### [[Level 13 to 14 Find the password stored that's stored in the  etc bandit_pass bandit14 that can only be read by user bandit14]]

### [[Level 14 to 15 Find the password by submitting the password of the current level to port 30000 on localhost]]

### [[Level 15 to 16 Find the password by submitting the password of the current level to port 30001 on localhost using SSL encryption]]

### [[Level 16 to 17 Find the password by submitting the password of the current level to a port on localhost in the range 31000 to 32000 - port scanning]]

### [[Level 17 to 18 Find the password by comparing passwords.new and passwords.old and finding the only line that has been changed between them.]]

### [[Level 18 to 19 Find the password in the readme file in the home directory. You must find a way to get the information without SSH]] 

### [[Level 19 to 20 Find the password in /etc/bandit_pass after you have used the setuid binary]]










