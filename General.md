# Mini Edit:

### Tendency

Each project have tendency, it is the base programming language you are using, PHP is tendency, Pascal, C, Python also, and LSL is too.
tendency have options too.

### Variables

Because we(I) maintain it as portable application, most paths are relative to default path declared in options, tendency
Simple editor for PHP, HTML, Pascal and C code file with highlighter.

#### Common

* Date:  Iso date formatted 
* DateTime: with time
* FileDate: iso formatted date by using - for all separators for file names
* FileDateTime: with time

* File: full path to file name
* FileName: filename without path with extension
* FileNickName: filename without path without extension
* FilePath: file path

* DefaultPath: default path in project options or tendency default path or setting, by order
* MainPath same as DefaultPath

* ProjectFile
* ProjectPath

#### For compile 

* Root:
* MainFile:
* MainFileName:
* MainFileNickName:

* OutputName: 

#### Other

* Home:
* EXE:
* MiniEdit:
* Workspace:

### Macros

You can put some macro inside file in comment lines, or documentation lines, it use documentation lines only if available in programming syntax, or fallback to comments

Example: 

```LSL

/**
    @name: FileName.lsl
    @description:

    @author: 
    @update: 2022-02-16
    @revision: 0.1
    @localfile: ?defaultpath\myproject\?filename
```

@localfile backup file name when save the file, it save to another folder automatically, as backup file, until now i dont check if localfile is newer than editing, i need an idea for it.

@updated: auto change to current date when saving, need to keep the rest line empty