# fsutil storageReserve findByID

```text
Usage: fsutil storageReserve findByID [options] <volume pathname> *
       fsutil storageReserve findByID [options] <volume pathname> <id>

Options:
   /v   Verbose mode - displays hex dump for $EA and $REPARSE_POINT data.

 Eg: fsutil storageReserve findByID c: *
     fsutil storageReserve findByID C: 2
     fsutil storageReserve findByID /v C: 2
```
