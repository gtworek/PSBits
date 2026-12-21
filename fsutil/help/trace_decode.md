# fsutil trace decode

```text
Usage   : fsutil trace decode [trace file path] [options]
          [trace file path]          - Path for the trace file to decode. When not specifing, we'll use the
                                       default path "Systemdrive\PerfLogs\Admin\Fsutil_NtfsTrace.etl".
Options : output=<output path>       - Output path for decoded trace
          format=<output format>     - Output format. Default = TXT.
                                       Supported format: CSV, XML, EVTX, TXT, No
   Eg   : fsutil trace decode
          fsutil trace decode C:\Temp\tracefile.etl
          fsutil trace decode C:\Temp\tracefile.etl output=c:\Temp\traceOutput.txt format=CSV
```
