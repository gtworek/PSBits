# fsutil dax queryFileAlignment

```text
Usage   : fsutil dax queryFileAlignment <filename> [options]
Options : q=<query flag>        - Query flag, see value options below: (Default is both)
            value: large        - Query for large page alignment.
                   huge         - Query for huge page alignment.
                   both         - Query for both large and huge page alignment.
            ** Note: huge page alignment query is limited to 64-bit architectures.
          n=<number of ranges>  - Number of output ranges. Default=all ranges.
          s=<file offset>       - Starting file offset of the range. Default=0.
          l=<length in bytes>   - Range length in bytes. Default=MAXLONGLONG-StartOffset.

   Eg : fsutil dax queryFileAlignment C:\Temp\sample.txt
      : fsutil dax queryFileAlignment C:\Temp\sample.txt q=large
      : fsutil dax queryFileAlignment C:\Temp\sample.txt q=huge n=10
      : fsutil dax queryFileAlignment C:\Temp\sample.txt q=both s=0x100 l=0x10000
      : fsutil dax queryFileAlignment C:\Temp\sample.txt q=both n=10 s=0x100 l=0x10000
```
