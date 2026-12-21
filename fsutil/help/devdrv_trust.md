# fsutil devdrv trust

```text
Usage: fsutil devdrv trust [/f] <volume path>

Trust the given developer volume. Developer volume filter attach policy is
honored only for a trusted developer volume.

Options:
   /f - Force dismount the volume for the change to take effect
        immediately even if the volume is in use.  Otherwise
        the volume is dismounted only if it is not in use.

Sample commands:
   fsutil devdrv trust D:
   fsutil devdrv trust /f D:
```
