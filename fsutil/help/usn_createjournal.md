# fsutil usn createJournal

```text
Usage   : fsutil usn createJournal <volume pathname> [options]
Options : m=<maximum size>     - Specifies the maximum size, in bytes, that NTFS allocates for the change journal.
          a=<allocation delta> - Specifies the size, in bytes, of memory allocation that is added to the end and
                                 removed from the beginning of the change journal.
          ** Note: If maximum size or allocation delta is not specified, the default size will be set based on your
                   current volume size.

   Eg : fsutil usn createJournal C:
        fsutil usn createJournal C: m=1000
        fsutil usn createJournal C: m=1000 a=100
```
