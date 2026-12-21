# fsutil file queryExtents

```text
Usage: fsutil file queryExtents [/R] <filename> [<startingvcn> [<numvcns>]] [<csv>]

   /R : If <filename> is a reparse point, open it rather than its target
   <startingvcn> : First VCN to query (if omitted, start at VCN 0)
   <numvcns> : Number of VCNs to query (if omitted or 0, query until EOF)
   <csv> : Display the result in csv format

 Eg: fsutil file queryExtents C:\Temp\sample.txt
     fsutil file queryExtents /R C:\Temp\sample.txt
     fsutil file queryExtents C:\Temp\sample.txt 10
     fsutil file queryExtents C:\Temp\sample.txt 10 100
     fsutil file queryExtents C:\Temp\sample.txt csv
```
