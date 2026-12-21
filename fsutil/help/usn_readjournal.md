# fsutil usn readJournal

```text
Usage   : fsutil usn readJournal <volume pathname> [options]
Options : minVer=<number> - Minimum Major Version of USN_RECORD to return. Default=2.
        : maxVer=<number> - Maximum Major Version of USN_RECORD to return. Default=4.
        : startUsn=<USN number> - USN to start reading the USN journal from. Default=0.
        : csv - Print the USN records in CSV format.
        : wait - wait for more records to be added to the USN journal.
        : tail - starts reading at the end of the USN journal. If wait is not specified it will just return. Overrides any startusn value.

     Eg : fsutil usn readJournal C:
        : fsutil usn readJournal C: minVer=2 maxVer=3 startUsn=88
        : fsutil usn readJournal C: startUsn=0xF00
        : fsutil usn readJournal C: wait
        : fsutil usn readJournal C: wait tail
        : fsutil usn readJournal C: csv
```
