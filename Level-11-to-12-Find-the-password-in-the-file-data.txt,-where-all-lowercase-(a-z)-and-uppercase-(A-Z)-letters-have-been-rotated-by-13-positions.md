### Level Goal 

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

### Commands you may need to solve this level

* `grep`
* `sort` 
* `uniq` 
* `strings` 
* `base64` 
* `tr` 
* `tar` 
* `gzip` 
* `bzip2`
* `xxd`

### Helpful Reading 

https://en.wikipedia.org/wiki/ROT13

***

### Method

`echo "Gur cnffjbeq vf WIAOOSFzMjXXBC0KoSKBbJ8puQm5lIEi" | tr 'N-ZA-Mn-za-m' 'A-Za-z'`

` tr 'N-ZA-Mn-za-m' 'A-Za-z'` performs ROT13 decryption, it takes the encrypted text and replaces letter with the letter 13 positions ahead or behind in the alphabet

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/c0f83d0e-5a87-4eab-af45-92a182d2a3bb)

### Answer 

`JVNBBFSmZwKKOP0XbFXOoW8chDz5yVRv`
 
*** 

### Tips and Summary
* Some systems have a `rot13` command that can encrypt and decrypt rot13 data, but sometimes it has to be installed. 
* The `tr` command stands for translate or transpose and is used to replace or delete characters in a system. 
 







