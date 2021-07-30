By default, poplog cannot run under docker without some special flags set to enable it to function.

```console
$ docker run --security-opt seccomp=/path/to/poplog-seccomp.json -it --name poplog-ubuntu ubuntu:20.04
# apt update && apt install -y wget
# wget "https://github.com/GetPoplog/Seed/releases/download/v0.0.1-test10/poplog_16.1-1_amd64.deb"
# apt install ./poplog_16.1-1_amd64.deb
```

This uses a custom [seccomp profile](https://docs.docker.com/engine/security/seccomp/) that can be downloaded from [here](https://github.com/GetPoplog/Seed/blob/main/docker/poplog_seccomp.json).

This is somewhat excessive in that it disables a lot of security features. A better approach (uninvestigated) would be to modify the [default security rule](https://github.com/moby/moby/blob/master/profiles/seccomp/default.json) to add the `personality` syscall to the allow list.

# TECHNICAL DETAILS:

## Poplog's Requirements
Poplog makes use of the `personality(2)` syscall which is banned by Docker's default security profile. This system call is used to get and set flags associated with the process that control fundamental aspects of how memory is used, amongst other things. Poplog requires two flags to be set.

 * READ_IMPLIES_EXEC, With this flag set, PROT_READ implies PROT_EXEC for mmap(2).
 * ADDR_NO_RANDOMIZE, With this flag set, disable address-space-layout randomization.

We believe we can work around the need for READ_IMPLIES_EXEC, insofar that we can re-use a 'hack' for AIX that replaces calls to `brk` and `sbrk` with calls to `mmap`. But unfortunately we do not have a work around for ADDR_NO_RANDOMIZE yet. The layout of Poplog's store is pervasive in the source code and we have not isolated which types of access that ASLR will impact.

## Docker Security Profiles

- Docker's security profiles are described in https://docs.docker.com/engine/security/seccomp/.
- The default profiles is here: https://github.com/moby/moby/blob/master/profiles/seccomp/default.json
- The default profile allows `personality` to be called only with the following values
   - 0x0, meaning disable all flags
   - 0x8, PER_LINUX32, meaning 32bit Linux personality (low-order byte is treated as a number not a bit flag)
   - 0x0x0020000, UNAME26, meaning uname will report using 2.6 version numbers
   - 0x0x0020008, UNAME26|PER_LINUX32
 - We need to add to this the following:
   - 0x0440000, READ_IMPLIES_EXEC|ADDR_NO_RANDOMIZE
 - We have added [a default security profile for use with Poplog](/GetPoplog/Seed/blob/main/docker/poplog_seccomp.json). This is a minimally relaxed profile. 


   