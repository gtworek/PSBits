# fsutil volume findShrinkBlocker

```text
Usage: fsutil volume findShrinkBlocker <volume path> [options]
Options : /noFileName                - Avoid printing filenames for each immovable/pinned file.
          /shrinkSize <SizeWithUnit> - The amount of space to shrink. SizeWithUnit should be
                                       in B/KB/MB/GB/TB/PB format. If no unit specified, size
                                       will be interpreted in bytes.
          /newSize <SizeWithUnit>    - The new size of the volume. SizeWithUnit should be in
                                       B/KB/MB/GB/TB/PB format. If no unit specified, size
                                       will be interpreted in bytes.
          *Note: /shrinkSize and /newSize cannot be specified at the same time.
                 If neither is specified, the default query starting point is 1/4 of the volume
                 size from the end.

   Eg : fsutil volume findShrinkBlocker C:
      : fsutil volume findShrinkBlocker /noFileName /shrinkSize 200MB C:
      : fsutil volume findShrinkBlocker C: /newSize 2GB
```
