The _Poplog-forest_ consists of three "trees" (it's a small forest, admittedly):

* The core Poplog system, which is housed in `$usepop/pop`
* The folders used for installed plug-ins, `$poplocal/local`
* The user's personal add-on folder, `$poplib`

This page describes the current plan for laying out these folders. As we get more serious about the package structure, we will almost certainly need to add a 4th tree to our forest for post-install add-ons, so we can cope with installations on read-only systems (e.g. appImage and snap).

```
$POPLOG_HOME_DIR
    L16                                                      [add]
    V16
    current_usepop -> V16
    local -> L16                                             [add]
    poplocalbin -> L16/psv                                   [add]
 
$poplocal/  <-- default to $usepop/.., correct as it stands
    local   <-- make this a symlink
    init.p
    vedinit.p
    auto/   <-- $poplocalauto, default is OK
    lib/
    psv/    <-- $poplocalbin as symlink
 
$poplib/    <-- ~/.poplog, alter default
    init.p
    vedinit.p
```