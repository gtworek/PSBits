# fsutil volume fileLayout

```text
Usage: fsutil volume fileLayout [options] <volume pathname> *
       fsutil volume fileLayout [options] <volume pathname> <file id>
       fsutil volume fileLayout [options] <full file path>

Options:
   /v   Verbose mode - displays attribute buffer hex dump for $EA and $REPARSE_POINT.

 Eg: fsutil volume fileLayout C: *
     fsutil volume fileLayout C: 5
     fsutil volume fileLayout C: 0x00040000000001bf
     fsutil volume fileLayout C:\$MFT
     fsutil volume fileLayout C:\Windows
     fsutil volume fileLayout /v C:\windows
```
