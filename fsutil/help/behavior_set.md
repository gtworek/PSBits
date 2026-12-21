# fsutil behavior set

```text
Usage: fsutil behavior set <option> <value>

<option>                         <values>
  allowExtChar                     <0|1>
  bugcheckOnCorrupt                <0|1>
  defaultNtfsTier                  <1-2>
  disable8dot3                     <0-3> | [<Volume Path> <0|1>]
  disableCompression               <0|1>
  disableCompressionLimit          <0|1>
  disableDeleteNotify              [NTFS|ReFS] <0|1>
  disableEncryption                <0|1>
  disableFileMetadataOptimization  <0-3>
  disableLastAccess                <0-3> | <0|1>
  disableSpotCorruptionHandling    <0-15>
  disableTxF                       [<Volume Path> <0|1>]
  disableWriteAutoTiering          [<Volume Path> <0|1>]
  enableMaximumHardLinks           <0|1>
  enableNonpagedNtfs               <0|1>
  enableReallocateAllDataWrites    [<Volume Path> <0|1>]
  encryptPagingFile                <0|1>
  memoryUsage                      <1|2>
  mftZone                          <1-100> (this value multiplied by 200 MB)
  parallelFlushOpenThreshold       <100-1,000,000>
  parallelFlushThreads             <0-44>
  quotaNotify                      <1-4,294,967,295> seconds
  symlinkEvaluation                [<L2L>|<L2R>|<R2L>|<R2R>:<0|1>] [...]

Some of these options require a reboot to take effect.

Please use "fsutil 8dot3name set /?" for more information on modifying the
shortname behavior of the volume or system.

For DisableDeleteNotify if neither "NTFS" nor "ReFS" is specified, "NTFS" is assumed.

MftZone is a reserved region of the disk used to make the MFT contiguous.  The
200 MB multiplier is only applicable for volumes > 1.5 GB.  Below this threshold
the multiplier is scaled based on volume size.

Sample SymlinkEvaluation command:
  "fsutil behavior set symlinkEvaluation L2L:1 L2R:0"
        - Will enable local to local symbolic links and disable local to
          remote symbolic links. It will not change the state of remote to
          remote links or remote to local links.
        - This operation takes effect immediately (no reboot required)
```
