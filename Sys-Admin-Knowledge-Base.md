### Archive, Compress, Unpack and Uncompress Files

tar -cvf [output file name with .tar suffix] [target path to a dir]: this will also copy the meta data and permission to a .tar file 

tar tvf [filename]: check what's in a .tar file

### Text Editing

o: insert a line immediately under current line.

yy: copy current line.

p: paste last copied line and append it at next line.

P: paste last copied line and append it before current line.

u: revert last modification by one step.

/: search key word in a file.

sed: a stream editor is used to perform basic text transformations on an input stream. example like: sed 's/world/globe/g' textFile.txt

du: summarize disk usage of each file, recursively for directories.

fmt: reformat  each  paragraph  in the FILE(s) fmt -u filename.txt

nl: print the content of the file with line numbers added.

cut: remove sections from each line of files.

df: report file system disk space usage

find
 
-iname i:ignore case;
 
-not -name: file names are not [name];
 
-type c(charactor)/s(symbolic)/f(file)/d(directory);

-size +(number) (size greater than this number); 

-mtime (modification time)；

-atime (access time);

**Linux Command Line**

text editor -> type something -> type escape and u: undo changes

:w!: save file without quitting the file 

