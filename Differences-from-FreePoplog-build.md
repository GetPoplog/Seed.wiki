Although GetPoplog closely adheres to the [FreePoplog](https://www.cs.bham.ac.uk/research/projects/poplog/freepoplog.html) x86_64 build, there are very minor differences due to core purpose of GetPoplog, which we call the linuxification of Poplog. This page lists those differences that, hopefully, are improvements to Poplog from the viewpoint of a general Linux user.

 - When building from source, GetPoplog installs Poplog in any location determined by the familiar `PREFIX` Makefile variable. By default we install to `/opt/poplog` rather than `/usr/local/poplog` because that reflects GetPoplog's ambition to be installed from standard repositories/stores, such as https://snapcraft.io/store and Ubuntu's apt repositories. 

 - The only addition to `$PATH` mades by GetPoplog is the `poplog` command-tool. This tool is used to launch any Poplog executable in a way that is immediately familiar to any experienced Poplog user (e.g. `poplog pop11`, `poplog ved myfile.p`). At the same time it avoids the problem of cluttering up the `$PATH` with many new executables that are invisible to new users and provides a linux-friendly way for new users to learn what is available (`poplog --help`).

 - The default value of `$poplib` is not `$HOME` but `$HOME/.poplog`. It is conventional for applications to store their per-user configuration in 'dot' files, which avoids cluttering up the view of the home folder. This brings Poplog into line with that convention. Nothing prevents a user from overriding this new default in their `~/.bash_profile` or similar init file.

