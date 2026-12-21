# fsutil devdrv untrust

```text
Usage: fsutil devdrv untrust [/f] <volume path>

Untrust the given developer volume. Developer volume filter attach policy is
not honored for an untrusted developer volume.

Options:
   /f - Force dismount the volume for the change to take effect
        immediately even if the volume is in use.  Otherwise
        the volume is dismounted only if it is not in use.

Sample commands:
   fsutil devdrv untrust D:
   fsutil devdrv untrust /f D:
```
