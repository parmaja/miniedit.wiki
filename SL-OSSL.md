### Setup

Download [lslint](https://github.com/Makopo/lslint) into same executable file of miniedit, or in path environment, I included it in my releases.

Also check [issue](https://github.com/Makopo/lslint/issues/102#issuecomment-1089572455)

### Linting

Press shift+f9 to lint the file, double click on message to go to the line.

### Syntax

miniEdit highlights comments differently, if it started with // or /* it is normal comments lines, but if you added * after it, miniedit considered as documentation lines like //* or /**, it highlight it with documentation color, I use for normal comment more dim color to tell my eyes ignore it, but documentation is more sharp color to read it.

### Macros

Use it in documentation comment /**

```lsl
    /**
        @localfile: ?defaultpath\MyProject\?basename
        @revision: 36
        @updated: 2022-02-16
    */
```

**localfile**: will save a backup file into defined folder/path, if it same file editing, no extra save happen

**updated**: Add the current date, changed every time you save it

**revision**: increment number each time you save it

You can use variables too in the file name started with ?, check [miniedit] , **please** define where "defaultpath" is in tendency of file


### Auto Complete

type "llOw" press ctrl+space to complete it to "llOwnerSay"

Also press ctrl+shift+space when cursor over function name, it show in hint the ll function params

### Help

press F1 when cursor over ll function, it open browser at function description

### Template

type "change" press ctrl+space, miniedit will add the whole empty event for you

```lsl
    changed(integer change)
    {

    }
```

Look at lsl.template file

### Temporary file

If the file started with sl_script_ that mean it come from Firestoarm viewer to edit it externally, miniedit hide and short the temp file into shorter name to make it readable.

Example:

    sl_script_myfile_733f55d2e73b1e80ae564d57d6cdacd1 to myfile_73