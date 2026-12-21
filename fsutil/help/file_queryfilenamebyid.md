# fsutil file queryFileNameById

```text
Usage: fsutil file queryFileNameById <volume pathname> <fileid>
   Eg: fsutil file queryFileNameById C:\ 0x00040000000001bf

This command also takes 128 bit fileid from ReFS.
Usage: fsutil file queryFileNameById <volume pathname> <upper 64 bits fileid> <lower 64 bits fileid>
   Eg: fsutil file queryFileNameById C:\ 0x600 0x10
```
