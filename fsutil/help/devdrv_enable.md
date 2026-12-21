# fsutil devdrv enable

```text
Usage: fsutil devdrv enable [/allowAv|/disallowAv]
   Eg: fsutil devdrv enable
   Eg: fsutil devdrv enable /allowAv
   Eg: fsutil devdrv enable /disallowAv

Enable developer volume support on this machine.

Options:
   /allowAv    - Specifies that developer volumes are to be protected by
                 antivirus filter.
   /disallowAv - Specifies that developer volumes need not be protected by
                 antivirus filter.

NOTE: If neither /allowAv nor /disallowAv is specified, antivirus policy for
developer volume is not configured and system default is to have developer
volumes protected by antivirus filter.
```
