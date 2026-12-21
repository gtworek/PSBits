# fsutil file setShortName

```text
Usage: fsutil file setShortName <filename> <shortname>
Options:
    shortname - Specifies the short name to set for the filename. Specifying
                an empty(zero-length) string (e.g. "") will remove the short
                file name if it exists for the file specified by the filename.

    Eg: fsutil file setShortName C:\testfile.txt testfile
        fsutil file setShortName C:\testfile.txt ""
```
