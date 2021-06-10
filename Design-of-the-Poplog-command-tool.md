## Aims

The `poplog` command tool is designed to do away with the need to include a `poplog.sh` script before you can use the Poplog commands of `pop11`, `prolog`, `clisp`, `ved`, `xved` etc. This has several benefits:

 - It makes Poplog much more familiar to new Linux/Unix users, working much like Python or Ruby with a single entry-point.
 - Scripting with Poplog is now as easy as scripting with Python/Ruby etc - no more detection of whether or not the `poplog.sh` script has been run etc.
 - It makes scripting safer because it prevents hijacking of the script through environment-variable manipulation.
 - It directly supports multiple Poplog versions without the need to manipulate environment-variables.
 - It keeps the environment-variables clean and easy to understand.
 - It prevents accidental command completions against Poplog's many scripts (e.g. `pu`).
 - It makes startup faster.

