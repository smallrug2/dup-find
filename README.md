# Duplicate File Finder (dup_find.py)
Curated by: smallrug2
License: MIT (see LICENSE file)


## What it does
Walks a directory tree, groups files by size first (fast path), then
SHA-256 hashes only size-collision candidates (chunked reads, progress
on stderr). Reports each duplicate group (files + wasted bytes) and
total reclaimable bytes. --delete is permanent (no trash) and requires --yes.


## Requirements
Python 3.8+ only - no extra packages needed (stdlib only).


## How to run
    python dup_find.py --help
    python dup_find.py --dir C:\Photos
    python dup_find.py --dir ./docs --min-kb 100
    python dup_find.py --dir ./media --delete --yes


## Platform
Windows + Linux + Mac: yes.


## Credits
- If this script helped you, a star on the repo is appreciated.
