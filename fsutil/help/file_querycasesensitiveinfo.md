# fsutil file queryCaseSensitiveInfo

```text
Usage: fsutil file queryCaseSensitiveInfo <directory name> [recursive [depth]]
Options:
    recursive   - Recursively traverse and query case sensitive attribute on subdirectories.
    depth       - Specifies the depth of subdirectories to traverse and query case sensitive
                  attribute on. A depth of 0 is the same as not specifying the 'recursive'
                  option. When depth is not specified, we'll travese all subdirectories.

Eg: fsutil file queryCaseSensitiveInfo C:\TempFolder
    fsutil file queryCaseSensitiveInfo C:\TempFolder recursive
    fsutil file queryCaseSensitiveInfo C:\TempFolder recursive 2
```
