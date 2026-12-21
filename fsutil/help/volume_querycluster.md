# fsutil volume queryCluster

```text
Usage: fsutil volume queryCluster <volume pathname> <cluster> [<cluster> ...]
   Eg: fsutil volume queryCluster C: 50 0x2000

   Attribute Value definitions:
   -----
   ^^^^^
   |||||- D = Data Attribute, I=Index Attribute, S=System Attribute, ?=Unknown
   ||||-- A = Deny defrag requests
   |||--- T = TxF system file
   ||---- S = NTFS System Metadata File
   |----- P = Page File
```
