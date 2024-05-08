### Level Goal 

The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work using mkdir. For example: mkdir /tmp/myname123. Then copy the datafile using cp, and rename it using mv (read the manpages!)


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
* `mkdir` 
* `cp` 
* `mv` 
* `file` 

### Helpful Reading 

https://en.wikipedia.org/wiki/Hex_dump

https://mayadevbe.me/posts/overthewire/bandit/level13/

https://en.wikipedia.org/wiki/List_of_file_signatures

https://en.wikipedia.org/wiki/Tar_(computing)

***

### Method

**Step 1: Move the `data.txt` file to the `/tmp/hannelore123/` directory** 

**Step 2: Revert the hex dump**

**Step 3: Decompress the file**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/29cbba6c-5649-4e9f-998a-e6f3b821d3c4)

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/9a88f1be-0540-44ca-8f62-0054c13bdc77)

_When trying to figure our what type of compression was used, you can look in the first few bits of the hex dump. The firt 4 that are highlighted above of `1f8b` mean that it was compressed with gzip. I found that using this link ---> https://en.wikipedia.org/wiki/List_of_file_signatures_

**I had to rename the reverted file to match the file type ending for gzip compression which is `.gz`** _the file then turned red which means the system now recognizes it as a `.gz` file._ 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/e215ad49-7e2b-4707-9986-218676b9765d)

**I decompressed the `revert_data.gz` file using the command `gzip -d revert_data.gz`.**

* the `-d` stands for decompress.

**When I looked at the file again, you can see that it is no longer red and no longer has the file ending `.gz` which means that it was decompressed from its `gzip` compression.** 

It still wasn't human readable after this decompression, so there was more decompression to be done! 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/4d4c7031-26b0-4165-8903-60e18a030f53)

**To find out what type of file revert_data was I used the `file` command. This told me that the file has `b2zip` compressed data, so my next decompression will be will `b2zip`.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/97681e4b-b766-4ee7-8c91-f1af14f95b04)'

**We once again must rename the file to match the compression type, so in this case `revert_data` will be `revert_data.bz2`**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/669e453c-86e6-4585-96fb-5661bd9d750d)

**We can decompress the file with `bzip2 -d revert_data.bz2` and we can see that the file went back from red to white again indicating that is has been decompressed from being `bzip2` compressed.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/bdd0307e-4708-41f4-a282-f83c3fed63d6)

**Alas the data still wasn't readable so more decompression had to commence. I did yet another `file revert_data` and found that the file had one more `gzip` compression done on it.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/19789bd9-f69b-41c5-a9cd-86ba173e8872)

**I changed the file ending like before to match `gzip` with `revert_data.gz`**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/d34ef101-66ee-43a9-9dfe-2461eab1cd0a)

**I decompressed the file with `gzip -d revert_data.gz` and catted the file and it still wasn't any semblance of an answer yet!**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/c32ce22a-44b9-44b8-8b63-53c14c3824b6)

**I did another `file revert_data` and found that the file is now a `tar` archive.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/7189c795-55d4-4032-bd53-511fc206eaeb)

**I renamed the file to match the tar compression file type as `revert_data.tar`.** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/ff8bf61f-39fb-4812-88c6-3b8af2df23c5)

**I used the command `tar -xf revert_data.tar` to decompress the file. When it decompressed it kept the `revert_data.tar` file but it also decompressed a new file called `data5.bin`** 

`-x` is used to extract files from an archive.
`-f` is used to specify the name of the archive file

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/fef45693-47e6-40aa-8c20-f3d359c207c0)

**When I decompressed the `data5.bin` tar archive file another file `data6.bin` showed up in the directory.**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/c95b58e0-4c58-4a43-8d4d-dab1542412ed)

**The file type of `data6.bin` is a `bzip2` file**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/17d74549-8dc0-422e-9fb1-d14650e4e1c4)

**rename and decompress data6.bz2** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/722f0a3f-09eb-4017-bfa4-302701e7e606)

**Decompressing `data6.bz2` just made the file into `data6`. I then found that this file type was another `tar` compression and did the `tar` decompression and it output another new file of `data8.bin`** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/764b27a2-0e24-45db-9e73-aa65b368a54b)

**`data8.bin` was compressed with `gzip`, so I renamed it and decompressed it AGAIN** 

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/cb3d7378-6ddf-42b7-a1a6-8e961caa64c5)

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/d22c4219-47ac-459f-b1c0-3be65b3ed964)

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/42f9c503-fccb-4402-a4ea-bce8a748c3ea)

**After `data8.bin.gz` was decompressed from a gzip file, I checked the see what the file type was for `data8.bin` and it was ASCII!!!**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/cdf6f5e2-91cb-425e-bb95-1c3f0f7428d1)

**Then I catted the file alas there was the glorious password!!!**

![image](https://github.com/Hsanokklis/Extracirruclar-TechJournal/assets/113212665/5c976b12-8cef-40c1-9a00-21d63a14eead)

### Answer 

`wbWdlBxEir4CaE8LaPhauuOo6pwRmrDw`
 
*** 

### Tips and Summary

* When doing file compression, you might have to rename the file to match the compression type. IE if you are using `gzip` you might have to rename the file to something like `data.txt.gz` for the system to recognize the file as a `gzip` compression file. 

* You can find compression types in a hex dump by looking the first few bytes of hex data. 
  * These are file signatures that can tell you what type of compression was used, but it might just be easier to use the `file` command as you are decompressing, if there are many decompression steps.







