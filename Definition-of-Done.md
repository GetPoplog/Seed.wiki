Our definition of done is the set of criteria we need to meet for completing a pull-request.

- Tested locally by the dev.
- CircleCI shows as green.
- Any significant chance is approved by another dev.
- Changes meet our standards - see below.
- Implementation uses our agreed toolset: note that build and runtime have different requirements

## Build-time Tools

- /bin/bash or /bin/sh for shell scripting (not /bin/csh)
- Widely available filters e.g. sed, grep, etc. If it is in busybox it's fine.
- Python3 (version 3.7+) for complex scripts


## Runtime Tools

- /bin/sh
- Compiled C code
- corepop

## Shell Scripting

- All shell variables will be quoted