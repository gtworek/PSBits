# fsutil devdrv clearFiltersAllowed

```text
Usage: fsutil devdrv clearFiltersAllowed [[/f] <volume path>]
   Eg: fsutil devdrv clearFiltersAllowed
   Eg: fsutil devdrv clearFiltersAllowed D:
   Eg: fsutil devdrv clearFiltersAllowed /f D:

Clear the list of allowed filters for the given developer volume or any developer
volume on this machine.

Options:
   /f      - Force dismount the specified volume for the change to take effect
             immediately even if the volume is in use.  Otherwise the volume,
             if specified, is dismounted only if it is not in use.
   /volume - If specified, the allowed list of filters is cleared only for this
             volume.
```
