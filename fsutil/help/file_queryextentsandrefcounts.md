# fsutil file queryExtentsAndRefCounts

```text
Usage: fsutil file queryExtentsAndRefCounts [/R] <filename> [<startingvcn> [<numvcns>]]

   /R : If <filename> is a reparse point, open it rather than its target
   <startingvcn> : First VCN to query (if omitted, start at VCN 0)
   <numvcns> : Number of VCNs to query (if omitted or 0, query until EOF)

 Eg: fsutil file queryExtentsAndRefCounts C:\Temp\sample.txt
```
