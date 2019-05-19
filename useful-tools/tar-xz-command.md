tar and xz tools to compress and uncompress

tar

option below need to be used, but only use one of them
-c: create a new archive
-x: extract out files from archive
-t: list archive
-r: append file to archive
-u: update files of archive


option below can be used
-z: gzip file, e.g. tar.gz
-j: bz2 file, e.g. tar.bz2, tar.lz
-Z: compress file
-v: show all the process
-J: xz file, e.g. tar.xz

option need to be used
-f: use archive name, must be the last parameter, and must be archive name
    behand this parameter

e.g. for compression
tar -cf all.tar *.jpg
tar -rf all.tar *.gif
tar -uf all.tar logo.gif
tar -tf all.tar
tar -xf all.tar

tar -cvf jpg.tar *.jpg
tar -czf jpg.tar.gz *.jpg
tar -cjf jpg.tar.bz2 *.jpg
tar -cZf jpg.tar.Z *.jpg

e.g. for extraction
tar -xvf file.tar
tar -xzvf file.tar.gz
tar -xjvf file.tar.bz2
tar -xZvf file.tar.Z

-----------------------------------------------------

xz

xz -d file.tar.xz  for extraction
xz -z file.tar     for compression

e.g.

create tar.xz file:
1> tar cvf file.tar file/
2> xz -z file.tar

extract tar.xz file:
1> xz -d file.tar.xz
2> tar xvf file.tar


-----------------------------------------------------

rar

rar a jpg.rar *.jpg

unrar e file.rar

--------------------------------------------------------

zip

zip jpg.zip *.jpg
zip -r jpg.zip directory/* directory/.[^.]*

unzip file.zip


