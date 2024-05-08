### Level Goal 

The credentials for the next level can be retrieved by submitting the password of the current level to a port on localhost in the range 31000 to 32000. 

First find out which of these ports have a server listening on them. Then find out which of those speak SSL and which don’t. 

There is only 1 server that will give the next credentials, the others will simply send back to you whatever you send to it.

`JQttfApK4SeyHwDlI9SXGR50qclOAil1` password for the last level 

### Commands you may need to solve this level

* `ssh`
* `telnet`
* `nc`
* `openssl`
* `s_client`
* `nmap`

### Helpful Reading 

https://www.digitalocean.com/community/tutorials/how-to-use-nmap-to-scan-for-open-ports

https://mayadevbe.me/posts/overthewire/bandit/level17/

https://david-varghese.medium.com/overthewire-bandit-level-16-level-17-c137701b3af1

***

### Method

**Step 1. Scan ports 31000-32000 on localhost using nmap, to find open ports with a server listening**

`nmap -p 31000-32000 localhost` 

`-p` means you are scanning for ports 

`localhost` is the target you are scanning

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/adc55b46-3ad8-495a-92ea-aafbe33fe1fe)

**Step 2: Figure out which ports speak SSL**

`openssl s_client -connect localhost:31790` 

_This is the port that worked. Finding this was just a matter of plug and chug._ 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/c7a5222a-e3f5-4ecd-a55b-43a36252c0ca)

_This also could be done with more in depth nmap command_ 

`nmap -sV -T4 localhost -p 31000-32000` 

`-T4` makes it so that it speeds the heck up 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/d2874b0f-9d59-4bd6-863d-62d9605eedb3)

**Here is RSA private key that was returned when I got the answer correct** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/ea7829a6-5f62-4d95-8e3e-8de6816518a0)

`-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAvmOkuifmMg6HL2YPIOjon6iWfbp7c3jx34YkYWqUH57SUdyJ
imZzeyGC0gtZPGujUSxiJSWI/oTqexh+cAMTSMlOJf7+BrJObArnxd9Y7YT2bRPQ
Ja6Lzb558YW3FZl87ORiO+rW4LCDCNd2lUvLE/GL2GWyuKN0K5iCd5TbtJzEkQTu
DSt2mcNn4rhAL+JFr56o4T6z8WWAW18BR6yGrMq7Q/kALHYW3OekePQAzL0VUYbW
JGTi65CxbCnzc/w4+mqQyvmzpWtMAzJTzAzQxNbkR2MBGySxDLrjg0LWN6sK7wNX
x0YVztz/zbIkPjfkU1jHS+9EbVNj+D1XFOJuaQIDAQABAoIBABagpxpM1aoLWfvD
KHcj10nqcoBc4oE11aFYQwik7xfW+24pRNuDE6SFthOar69jp5RlLwD1NhPx3iBl
J9nOM8OJ0VToum43UOS8YxF8WwhXriYGnc1sskbwpXOUDc9uX4+UESzH22P29ovd
d8WErY0gPxun8pbJLmxkAtWNhpMvfe0050vk9TL5wqbu9AlbssgTcCXkMQnPw9nC
YNN6DDP2lbcBrvgT9YCNL6C+ZKufD52yOQ9qOkwFTEQpjtF4uNtJom+asvlpmS8A
vLY9r60wYSvmZhNqBUrj7lyCtXMIu1kkd4w7F77k+DjHoAXyxcUp1DGL51sOmama
+TOWWgECgYEA8JtPxP0GRJ+IQkX262jM3dEIkza8ky5moIwUqYdsx0NxHgRRhORT
8c8hAuRBb2G82so8vUHk/fur85OEfc9TncnCY2crpoqsghifKLxrLgtT+qDpfZnx
SatLdt8GfQ85yA7hnWWJ2MxF3NaeSDm75Lsm+tBbAiyc9P2jGRNtMSkCgYEAypHd
HCctNi/FwjulhttFx/rHYKhLidZDFYeiE/v45bN4yFm8x7R/b0iE7KaszX+Exdvt
SghaTdcG0Knyw1bpJVyusavPzpaJMjdJ6tcFhVAbAjm7enCIvGCSx+X3l5SiWg0A
R57hJglezIiVjv3aGwHwvlZvtszK6zV6oXFAu0ECgYAbjo46T4hyP5tJi93V5HDi
Ttiek7xRVxUl+iU7rWkGAXFpMLFteQEsRr7PJ/lemmEY5eTDAFMLy9FL2m9oQWCg
R8VdwSk8r9FGLS+9aKcV5PI/WEKlwgXinB3OhYimtiG2Cg5JCqIZFHxD6MjEGOiu
L8ktHMPvodBwNsSBULpG0QKBgBAplTfC1HOnWiMGOU3KPwYWt0O6CdTkmJOmL8Ni
blh9elyZ9FsGxsgtRBXRsqXuz7wtsQAgLHxbdLq/ZJQ7YfzOKU4ZxEnabvXnvWkU
YOdjHdSOoKvDQNWu6ucyLRAWFuISeXw9a/9p7ftpxm0TSgyvmfLF2MIAEwyzRqaM
77pBAoGAMmjmIJdjp+Ez8duyn3ieo36yrttF5NSsJLAbxFpdlc1gvtGCWW+9Cq0b
dxviW8+TFVEBl1O4f7HVm6EpTscdDxU+bCXWkfjuRb7Dy9GOtt9JPsX8MBTakzh3
vBgsyi/sN3RqRBcGU40fOoZyfAMT8s1m/uYv52O6IgeuZ/ujbjY=
-----END RSA PRIVATE KEY-----`

**Step 3: Save the private key** 

`mkdir /tmp/sshkey17`
`cd /tmp/sshkey17`
`touch private17.key`
`nano private17.key`

* I saved it in nano 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/ad497b26-e39a-49a6-a707-94a9abdd7b92)

**Step 4: change the permission of the RSA file so that other users cannot access it** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/7e92344d-5e9d-4662-a0bc-d12f8188f748)

**Step 5: SSH to bandit17 to find the password**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/a1556b61-480b-46fb-a42a-9f824ac21b09)

**Find the password in the `/etc/bandit_pass/bandit17` file** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/7e5e7793-96b9-4f12-a312-150a10e550bb)


### Answer 

`VwOSWtCA7lRKkTfbr2IDh6awj9RNZM5e`
 
*** 

### Tips and Summary
* The `/tmp` directory is used for temporary file storage by programs or users. 
   * files are typically deleted after the system reboots 
   * Shared by all users in the system 
   * Anyone can use the directory, the permissions are permissive 
   








