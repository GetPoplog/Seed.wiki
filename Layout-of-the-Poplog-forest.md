The _Poplog-forest_ consists of three "trees" (it's a small forest, admittedly):

* The core Poplog system, which is housed in `$usepop/pop` and should be versioned
* The folders used for unstructured add-ons, `$poplocal/local`
* The user's personal add-on folder, `$poplib`

This page describes the current plan for laying out these folders. As we get more serious about the package structure, we will almost certainly need to add a 4th tree to our forest for post-install add-ons, so we can cope with installations on read-only systems (e.g. appImage and snap).

# The base installation's Poplog-tree

Each tree has three significant locations. There's no standard names for these so in this document we call them the _prefix_, the _home_ and the _content_. The home acts as the parent to one or more versions of the content. So if Poplog is installed in `/opt/poplog` then 

 - the prefix is `/opt`
 - the home is `/opt/poplog`
 - the content is `/opt/poplog/current_usepop` (there may be multiple versions)

The structure of the base Poplog-tree is as follows:

```
$PREFIX                                - prefix
    poplog/                            - home
        current_usepop -> V16
        V16/                           - content (versioned)
            pop/
                com/...
                doc/...
                lib/
                    auto/...
                    lib/...
                    include/...
                    psv/...            - poplog saved images
                    <more> 
                lisp/...               - Common Lisp
                obj/...
                packages/...
                plog/...               - Prolog
                pml/...                - Standard ML
                pop/...
                ref/...
                src/...
                teach/...
                ved/...
                x/...
```
 
$poplocal/  <-- default to $usepop/../../poplocal - will need a change
    local/
        auto/   <-- $poplocalauto, default is OK
        lib/
        psv/    <-- $poplocalbin - will need a change
 
$poplib/    <-- ~/.poplog, alter default
    init.p
    vedinit.p
```