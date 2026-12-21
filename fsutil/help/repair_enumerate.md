# fsutil repair enumerate

```text
Usage: fsutil repair enumerate <volume pathname> [<LogName>]

 LogName: $Corrupt - The set of confirmed corruptions in the volume
                     (default when LogName is not specified)
 LogName: $Verify  - A set of potential, unverified corruptions in the volume

 Eg: fsutil repair enumerate C:
     fsutil repair enumerate C: $Corrupt
     fsutil repair enumerate C: $Verify
```
