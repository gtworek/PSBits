# fsutil volume allocationReport

```text
/? is an invalid parameter.
Usage : fsutil volume allocationReport [options] <volume pathname>

Options:
   /tier <tier type> - Displays allocation information for the selected storage tier only.
                         Supported tier types: capacity, performance.
   /v                - Verbose mode, displays each files under system file folders.

 Eg: fsutil volume allocationReport C:
     fsutil volume allocationReport /tier capacity C:
     fsutil volume allocationReport C: /v /tier performance
```
