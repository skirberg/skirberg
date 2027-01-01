# The record

Each dated file lists the newest commit of every public repository that day. The `.ots` file beside it is its timestamp in Bitcoin, made with [OpenTimestamps](https://opentimestamps.org). Together they show that this code, and all the history behind it, existed by that date. They do not show who wrote it.

To check one, drop both files on opentimestamps.org, or:

```bash
pip install opentimestamps-client
ots verify record/2027-01-01.txt.ots
```

Bitcoin takes a few hours to confirm a new one.
