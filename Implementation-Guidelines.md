GetPoplog seeks to provide automation of the build and packaging process using familiar Unix tools. We try to keep our dependencies relatively light and very widely available on all Unixes.

- `/bin/bash` is our preferred scripting language.
  - `/bin/dash` is an acceptable alternative for scripting.
- `GNU Make` is our preferred build tool.
  - We hope to move to `just` in the not-too-distant future.
- `Python3` - any version that is at least 6 months old.
  - Python2 is not acceptable.