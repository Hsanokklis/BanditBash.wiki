### Level Goal 

The password for the next level is stored in /etc/bandit_pass/bandit14 and can only be read by user bandit14. For this level, you don’t get the next password, but you get a private SSH key that can be used to log into the next level. Note: localhost is a hostname that refers to the machine you are working on


### Commands you may need to solve this level

* `ssh`
* `telnet`
* `nc`
* `openssl`
* `s_client`
* `nmap`

### Helpful Reading 

https://help.ubuntu.com/community/SSH/OpenSSH/Keys

https://home.adelphi.edu/~ni21347/cybersecgames/OverTheWire/Bandit/index.html#:~:text=Bandit%20Level%2013%20%E2%86%92%20Level%2014&text=The%20password%20for%20the%20next%20level%20is%20stored%20in%20%2Fetc,log%20into%20the%20next%20level.

***

### Method

**This is the private key stored in the `sshkey.private file in the bandit13 directory.** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/c5350d95-129c-45a3-abb4-a70dea44b912)

`-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAxkkOE83W2cOT7IWhFc9aPaaQmQDdgzuXCv+ppZHa++buSkN+
gg0tcr7Fw8NLGa5+Uzec2rEg0WmeevB13AIoYp0MZyETq46t+jk9puNwZwIt9XgB
ZufGtZEwWbFWw/vVLNwOXBe4UWStGRWzgPpEeSv5Tb1VjLZIBdGphTIK22Amz6Zb
ThMsiMnyJafEwJ/T8PQO3myS91vUHEuoOMAzoUID4kN0MEZ3+XahyK0HJVq68KsV
ObefXG1vvA3GAJ29kxJaqvRfgYnqZryWN7w3CHjNU4c/2Jkp+n8L0SnxaNA+WYA7
jiPyTF0is8uzMlYQ4l1Lzh/8/MpvhCQF8r22dwIDAQABAoIBAQC6dWBjhyEOzjeA
J3j/RWmap9M5zfJ/wb2bfidNpwbB8rsJ4sZIDZQ7XuIh4LfygoAQSS+bBw3RXvzE
pvJt3SmU8hIDuLsCjL1VnBY5pY7Bju8g8aR/3FyjyNAqx/TLfzlLYfOu7i9Jet67
xAh0tONG/u8FB5I3LAI2Vp6OviwvdWeC4nOxCthldpuPKNLA8rmMMVRTKQ+7T2VS
nXmwYckKUcUgzoVSpiNZaS0zUDypdpy2+tRH3MQa5kqN1YKjvF8RC47woOYCktsD
o3FFpGNFec9Taa3Msy+DfQQhHKZFKIL3bJDONtmrVvtYK40/yeU4aZ/HA2DQzwhe
ol1AfiEhAoGBAOnVjosBkm7sblK+n4IEwPxs8sOmhPnTDUy5WGrpSCrXOmsVIBUf
laL3ZGLx3xCIwtCnEucB9DvN2HZkupc/h6hTKUYLqXuyLD8njTrbRhLgbC9QrKrS
M1F2fSTxVqPtZDlDMwjNR04xHA/fKh8bXXyTMqOHNJTHHNhbh3McdURjAoGBANkU
1hqfnw7+aXncJ9bjysr1ZWbqOE5Nd8AFgfwaKuGTTVX2NsUQnCMWdOp+wFak40JH
PKWkJNdBG+ex0H9JNQsTK3X5PBMAS8AfX0GrKeuwKWA6erytVTqjOfLYcdp5+z9s
8DtVCxDuVsM+i4X8UqIGOlvGbtKEVokHPFXP1q/dAoGAcHg5YX7WEehCgCYTzpO+
xysX8ScM2qS6xuZ3MqUWAxUWkh7NGZvhe0sGy9iOdANzwKw7mUUFViaCMR/t54W1
GC83sOs3D7n5Mj8x3NdO8xFit7dT9a245TvaoYQ7KgmqpSg/ScKCw4c3eiLava+J
3btnJeSIU+8ZXq9XjPRpKwUCgYA7z6LiOQKxNeXH3qHXcnHok855maUj5fJNpPbY
iDkyZ8ySF8GlcFsky8Yw6fWCqfG3zDrohJ5l9JmEsBh7SadkwsZhvecQcS9t4vby
9/8X4jS0P8ibfcKS4nBP+dT81kkkg5Z5MohXBORA7VWx+ACohcDEkprsQ+w32xeD
qT1EvQKBgQDKm8ws2ByvSUVs9GjTilCajFqLJ0eVYzRPaY6f++Gv/UVfAPV4c+S0
kAWpXbv5tbkkzbS0eaLPTKgLzavXtQoTtKwrjpolHKIHUz6Wu+n4abfAIRFubOdN
/+aLoRQ0yBDRbdXMsZN/jvY44eM+xRLdRVyMmdPtP8belRi2E2aEzA==
-----END RSA PRIVATE KEY-----`

**I went to the `/home` directory and then `cd` to user `bandit14` because this user is the only one that can read the password file. I found the `.ssh` in this users directory, but I do not have permission to access it.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/9918d212-a1fa-4d72-ae8f-73288f20788e)

**I initially tried to ssh to bandit14, but without using the private key file. In order to actually get to bandit 14, I had to use the `sshkey.private` file. I also had to do it over port `2220` to get the ssh to work.** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/80157e68-c814-4950-8549-75bd747089de)

**`ls -a` to find the hidden `.ssh` directory**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4560a834-955e-486e-8994-84add758dd0b)

**`cd` to `.ssh` and `ls` to display the `authorized_keys` file (thats only readable by the bandit14 user!)** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/6160015b-14b7-4e2f-b890-b7b0443d57b8)

**`cat` the `authorized_keys` file to get the public key!** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/380d1608-d27b-429a-a47d-733ece986654)

`ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDGSQ4TzdbZw5PshaEVz1o9ppCZAN2DO5cK/6mlkdr75u5KQ36CDS1yvsXDw0sZrn5TN5zasSDRaZ568HXcAihinQxnIROrjq36OT2m43BnAi31eAFm58a1kTBZsVbD+9Us3A5cF7hRZK0ZFbOA+kR5K/lNvVWMtkgF0amFMgrbYCbPpltOEyyIyfIlp8TAn9Pw9A7ebJL3W9QcS6g4wDOhQgPiQ3QwRnf5dqHIrQclWrrwqxU5t59cbW+8DcYAnb2TElqq9F+BiepmvJY3vDcIeM1Thz/YmSn6fwvRKfFo0D5ZgDuOI/JMXSKzy7MyVhDiXUvOH/z8ym+EJAXyvbZ3 rudy@localhost`


Once logged into the bandit14 user, I was able to access the `/etc/bandit_pass/bandit14` file to get the password

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/6a91e1d1-c364-48ec-b585-081100b4394c)


### Answer 

`fGrHPx402xGC7U7rXKDaxiWFTOiF0ENq`
 
*** 

### Tips and Summary
* The private key is kept on the computer you log in from, and the public key is stored on the `.ssh/authorized_keys` file on all the computers you want to log in to. 
* When you log into a computer, the SSH server uses the public key to "lock" messages in a way that can only be unlocked by your private key. 
* The `ssh -i` option is used to specify the path to the private key file that should be used for authentication when connecting to an SSH (Secure Shell) server. 
* `-i` is followed by the path to the private key file. It stands for "identity file."







