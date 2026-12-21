# fsutil repair set

```text
Usage: fsutil repair set <volume pathname> <flags>

 Values: 0 - Disable general repair
         1 - Enable general repair
         9 - Enable general repair and warn about potential data loss (default)
      0x10 - Disable general repair and bugcheck once on first corruption.
             Before this option can be set you must first enable
             bugCheckOnCorrupt mode and then reboot.
             To enable: fsutil behavior set bugcheckOnCorrupt 1

 Eg: fsutil repair set C: 0
     fsutil repair set C: 0x10
```
