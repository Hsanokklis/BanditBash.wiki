### Level Goal 

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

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

### Helping Reading 

https://ryanstutorials.net/linuxtutorial/piping.php


***

### Method

`cat data.txt | sort -n | uniq -c`

`cat data.txt` displays the the contents of the `data.txt` file 

`|` says that what follows it will apply to the data within the `data.txt` file 

`sort -n` says that the data that has been catted will be sorted with `-n` 

`uniq c` counts the number of unique lines and `-c` prefixs each line with the amount of times a line is printed 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/6d5bba26-e318-4579-b3c0-52c1484782f5)


![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4769532a-4159-4e23-a3c7-5f795f7520e2)


_This is another way that just spits out just the answer without having to look_ 

`cat data.txt | sort -n | uniq -u` 

`cat data.txt` is going to output the data within the `data.txt` file 

`sort -n` says that the data that has been catted will be sorted with `-n` 

`uniq -u` will display only the lines that are unique (but it assumes its been sorted

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/66e9661b-baa2-49aa-b5a6-e49445da6bb9)


_This way also works, the only difference is that it does not sort it by numerical value_ 

`cat data.txt | sort | uniq -u`

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/5be085e0-3b51-443c-99d7-6619886ac1a9)


### Answer 

`EN632PlfYiZbn3PhVK3XOGSlNInNE00t`
 
*** 

### Tips and Summary

* `uniq` is used to filter out or display unique lines in a sorted input
  * `-c` will prefix each line with a count of the number of times it appears in the input
  * `-u` returns only the lines that are unique
  * `-d` displays only line that are repeated
* When using the `sort` command without `-n` the program will sort the data in the `data.txt` file by lexicographical order by default, and omit any lines that are duplicates. If there are numerical values along with alphabetical values it might not be in order but duplicate lines will be omitted. 






