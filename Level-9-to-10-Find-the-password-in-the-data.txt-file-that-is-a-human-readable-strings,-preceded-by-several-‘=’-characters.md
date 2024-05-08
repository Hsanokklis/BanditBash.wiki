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

`strings data.txt` 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/0653d963-1761-4802-b224-b5a9138530db)

**To narrow down the search even more I used `grep "=="` so that it would show me the strings that were preceeded by `==`.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/be504610-8b82-476f-99fe-43ef103bed11)

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4b487e58-7421-44c1-a3ca-6c58e0b53cdf)

### Answer 

`G7w8LIi6J3kTb8A7j9LgrywtEUlyyp6s`
 
*** 

### Tips and Summary
* `strings` is a command that extracts human readable strings from a file 







