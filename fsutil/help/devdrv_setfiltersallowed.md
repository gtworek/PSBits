# fsutil devdrv setFiltersAllowed

```text
Usage: fsutil devdrv setFiltersAllowed [[/f] /volume <volume path>] "filter1, filter 2, ..."
   Eg: fsutil devdrv setFiltersAllowed "filter1, filter 2"
   Eg: fsutil devdrv setFiltersAllowed /volume D: filter1,filter2
   Eg: fsutil devdrv setFiltersAllowed /f /volume D: filter1,filter2

Set the list of allowed filters for the given developer volume or any developer
volume on this machine.

Options:
   /f      - Force dismount the specified volume for the change to take effect
             immediately even if the volume is in use.  Otherwise the volume,
             if specified, is dismounted only if it is not in use.
   /volume - If specified, the allowed list of filters is set only for this
             volume.
```
