# fsutil trace start

```text
help is an invalid parameter.
Usage   : fsutil trace start [options]
Options : output=<output path>      - Path of the output trace file. The default path is
                                      "Systemdrive\PerfLogs\Admin".
          keywords=<keywords value> - Trace keywords to enable. Default is to trace all keywords.
                                      Both numeric and string keywords are supported, use "+" to combine
                                      them, e.g. "Keywords=0x1010+CREATE" to trace INDEXES, WRITE and
                                      CREATE keywords.
                                      Supported keywords are as follows:
                                      COMMON              0x0000000000000001
                                      HASH_TABLE          0x0000000000000002
                                      DAX                 0x0000000000000004
                                      READ                0x0000000000000008
                                      WRITE               0x0000000000000010
                                      COMPRESSED          0x0000000000000020
                                      EFS                 0x0000000000000040
                                      MFT                 0x0000000000000080
                                      VOLBITMAP           0x0000000000000100
                                      CREATE              0x0000000000000200
                                      ALTSTREAMS          0x0000000000000400
                                      OBJID               0x0000000000000800
                                      INDEXES             0x0000000000001000
                                      TXFKTM              0x0000000000002000
                                      TXFRECOVERY         0x0000000000004000
                                      TXFRM               0x0000000000008000
                                      TXFFCB              0x0000000000010000
                                      SELFHEAL            0x0000000000020000
                                      HEALBITMAP          0x0000000000040000
                                      USNJRNL             0x0000000000080000
                                      DELNOTIFY           0x0000000000100000
                                      LOGFILE             0x0000000000200000
                                      FLUSH               0x0000000000400000
                                      SCRUB               0x0000000000800000
                                      STATUS_DEBUG        0x0000000001000000
                                      FRSCONSOLIDATION    0x0000000002000000
                                      ALLOC_FREE_CLUS     0x0000000004000000
                                      OPERATIONS          0x0000000008000000
                                      HOTFIX              0x0000000010000000
                                      VOLUME              0x0000000020000000
                                      CACHESUP            0x0000000040000000
                                      DEVIOSUP            0x0000000080000000
                                      FSCTRL              0x0000000100000000
                                      MFT_ATTR_LIST       0x0000000200000000
                                      MOUNT               0x0000000400000000
                                      CACHEDRUNS          0x0000000800000000
                                      SHARING_VIOLATION   0x0000001000000000
                                      ACCESS_DENIED       0x0000002000000000

          level=<trace level value> - Trace level to enable. Default is level 2 (error).
                                      Supported trace levels:
                                      1 - TRACE_LEVEL_CRITICAL - Abnormal exit or termination events
                                      2 - TRACE_LEVEL_ERROR - Severe error events
                                      3 - TRACE_LEVEL_WARNING - Warning events such as allocation failures
                                      4 - TRACE_LEVEL_INFORMATION - Non-error events such as entry or exit events
                                      5 - TRACE_LEVEL_VERBOSE - Detailed trace events

   Eg   : fsutil trace start output=C:\Temp\tracefile.etl keywords=0x3f00000000 level=4
          fsutil trace start keywords=0x1010+CREATE
```
