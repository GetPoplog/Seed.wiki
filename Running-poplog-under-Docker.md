By default, poplog cannot run under docker without some special flags set to enable it to function.

```console
$ docker run --security-opt seccomp=unconfined -it --name poplog-ubuntu ubuntu:20.04
# apt update && apt install -y wget
# wget "https://github.com/GetPoplog/Seed/releases/download/v0.0.1-test10/poplog_16.1-1_amd64.deb"
# apt install ./poplog_16.1-1_amd64.deb
```

This is somewhat excessive in that it disables a lot of security features. A better approach (uninvestigated) would be to modify the [default security rule](https://github.com/moby/moby/blob/master/profiles/seccomp/default.json) to add the `personality` syscall to the allow list.

### TECHNICAL ASIDE:
Poplog makes use of the `personality(2)` syscall which is banned by Docker's default security profile. Unfortunately this is hard to work around due to the fact Poplog needs to disable address randomization as the assumption of predictable page layout is pervasive throughout the system. 