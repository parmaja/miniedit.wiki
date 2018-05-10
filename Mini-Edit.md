# Mini Edit:

### About
Simple editor for PHP, HTML, Pascal and C code file with highlighter.

### Features
 - Fast and Portable:
It is fast and it must work as portable application. all paths can be relation to current directory or current drive, you can use / for current drive and . or .. for current directory.

For example
```
 ./index.php
 ../html/index.php
 /web/html/index.php
```
 - Support opening files by passing a command line argument
 - One instance 
 - UTF8 Untils now, i need to write function to detect file encoding
 - Using TSynEdit that come in Lazarus, so it is support all syntax that TSynEdit support it.

***
The project derived from my old project LightPHPEdit build with Delphi 7, but i moved to Lazarus to make it work on Linux, still need more hard work to remove/enhance Debug and Execute.

###Download
Until now there is no binary releases
you can download the source from github or using git client or svn client

For Subversion (SVN) users
http://svn.github.com/parmaja/miniedit.git

### Compile

 - FPC 2.4.0 or later
 - Lazarus last update from svn repo
 - MiniLib from http://sourceforge.net/projects/minilib

