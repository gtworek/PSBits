# fsutil file setCaseSensitiveInfo

```text
Usage: fsutil file setCaseSensitiveInfo <directory name> [<enable>|<disable>] [recursive [depth]]
Options:
    enable      - Enable case sensitive attribute on <directory name>
                  (Default if not specified).
    disable     - Disable case sensitive attribute on <directory name>.
    recursive   - Recursively traverse and set case sensitive attribute on subdirectories.
    depth       - Specifies the depth of subdirectories to traverse and set case sensitive
                  attribute on. A depth of 0 is the same as not specifying the 'recursive'
                  option. When depth is notspecified, we'll travese all subdirectories.

Eg: fsutil file setCaseSensitiveInfo C:\TempFolder enable
    fsutil file setCaseSensitiveInfo C:\TempFolder disable
    fsutil file setCaseSensitiveInfo C:\TempFolder enable recursive
    fsutil file setCaseSensitiveInfo C:\TempFolder enable recursive 2
```
