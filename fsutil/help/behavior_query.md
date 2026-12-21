# fsutil behavior query

```text
Usage: fsutil behavior query <option>

<options>
  allowExtChar
  bugcheckOnCorrupt
  defaultNtfsTier
  disable8dot3 [<Volume Path>]
  disableCompression
  disableCompressionLimit
  disableDeleteNotify [NTFS|ReFS]
  disableEncryption
  disableFileMetadataOptimization
  disableLastAccess
  disableSpotCorruptionHandling
  disableTxF [<Volume Path>]
  disableWriteAutoTiering [<Volume Path>]
  enableMaximumHardLinks
  enableNonpagedNtfs
  enableReallocateAllDataWrites [<Volume Path>]
  encryptPagingFile
  memoryUsage
  mftZone
  parallelFlushOpenThreshold
  parallelFlushThreads
  quotaNotify
  symlinkEvaluation

Please use "fsutil 8dot3name query /?" for more information.
For disableDeleteNotify if neither "NTFS" nor "ReFS" is specified, both values are shown.
```
