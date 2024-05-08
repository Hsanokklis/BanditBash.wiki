### Level Goal 

The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL encryption.

`jN2kgmIXJ6fShzhT2avhotn4Zcka6tnt` password for the last level 

### Commands you may need to solve this level

**Helpful note:** Getting “HEARTBEATING” and “Read R BLOCK”? Use -ign_eof and read the “CONNECTED COMMANDS” section in the manpage. Next to ‘R’ and ‘Q’, the ‘B’ command also works in this version of that command…

* `ssh`
* `telnet`
* `nc`
* `openssl`
* `s_client`
* `nmap`

### Helpful Reading 

https://en.wikipedia.org/wiki/Transport_Layer_Security#SSL_1.0,_2.0,_and_3.0

https://www.feistyduck.com/library/openssl-cookbook/online/

***

### Method

**Used commands `s_client` and `openssl`**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/9f5b01e5-fd4b-426b-be01-db1617058d50)

_It comes up with all this fun encryption jazz which is must longer, but this is the start of it_ 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/458bd5b5-fff9-4c4b-99af-9898a0900005)


**Inputting the password form the last level to get the correct password**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/9336ac6b-9ea7-472f-ab0a-9d1fae09a68e)








### Answer 

`JQttfApK4SeyHwDlI9SXGR50qclOAil1`
 
*** 

### Tips and Summary
* Transport Layer Security (TLS) is a [cryptographic protocol](https://en.wikipedia.org/wiki/Cryptographic_protocol) designed to provide communications security over a computer network.
   * The TLS protocol aims primarily to provide security, including privacy, confidentiality, integrity, and authenticity through the use of cryptography, such as the use of [certificates](https://en.wikipedia.org/wiki/Public_key_certificate), between two or more communicating computer applications.
   * TLS builds on the now-deprecated SSL (Secure Sockets Layer) specifications
* The `s_client` command in OpenSSL is a versatile tool for acting as an SSL/TLS client. It allows you to initiate a connection to an SSL/TLS server, typically a web server (HTTPS), and interact with it!
* The `openssl` command is a powerful and versatile tool for working with cryptographic operations and protocols. It is part of the OpenSSL toolkit, an open-source implementation of the SSL (Secure Sockets Layer) and TLS (Transport Layer Security) protocols, as well as a general-purpose cryptography library.









