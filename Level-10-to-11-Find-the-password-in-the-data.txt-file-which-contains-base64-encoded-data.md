### Level Goal 

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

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

***

### Method

`base64 -d data.txt` 

`-d` is used to decode from base64

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4eda4e43-009a-4c7e-8a84-e5335cb859ce)

### Answer 

`6zPeziLdR2RKNdNYFNb6nVCKzphlXHBM`
 
*** 

### Tips and Summary
* `base64` command is used to encode and decode base64 data







