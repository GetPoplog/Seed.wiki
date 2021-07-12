The _Poplog-forest_ consists of three "trees" (it's a small forest, admittedly):

* The core Poplog system, which is housed in `$usepop/pop` and should be versioned
* The folders used for unstructured add-ons, `$poplocal/local`
* The user's personal add-on folder, `$poplib`

This page describes the current plan for laying out these folders. As we get more serious about the package structure, we will almost certainly need to add a 4th tree to our forest for post-install add-ons, so we can cope with installations on read-only systems (e.g. appImage and snap).

```
$POPLOG_HOME_DIR
    V16
    current_usepop -> V16

 
$poplocal/  <-- default to $usepop/../../poplocal - will need a change
    local/
        init.p      } need to alter pop11_compile.p, sysinitcomp() & the associated REF SYSTEM
        vedinit.p   }
        auto/   <-- $poplocalauto, default is OK
        lib/
        psv/    <-- $poplocalbin - will need a change
 
$poplib/    <-- ~/.poplog, alter default
    init.p
    vedinit.p
```