Welcome to the -Unix-and-Shell-Programming-16CS33-Assignment wiki!
Command : zforce , zgrep

 Description-zforce: zforce forces a .gz extension on all gzip files so that gzip will not compress them twice.

Syntax: zforce filename

command explanation: first create a text file then using zforce zip the particular file.
![](https://github.com/manjirigunaji/-Unix-and-Shell-Programming-16CS33-Assignment/blob/master/zforce.jpeg)
    
 Description-zgrep: zgrep is used to invoke the grep on compressed or gziped files. All options specified are passed directly to grep. If no file is specified, then the standard input is decompressed if necessary and fed to grep. Otherwise the given files are uncompressed if necessary and fed to grep.

Syntax: zgrep [ grep_options ] filename

command explanation: first create a text file then using gzip zip the file then using zgrep command  specify the words which you want to find in a file.
![](https://github.com/manjirigunaji/-Unix-and-Shell-Programming-16CS33-Assignment/blob/master/zgrep.jpeg)