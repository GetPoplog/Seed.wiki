# Background

The Poplog system is delivered as a collection of files (or "tree") that is loosely organised but delivers some rich capabilities:

 - libraries that are loaded explicitly (via `lib`) 
 - libraries that are loaded if-needed (via `uses`) 
 - variables whose definitions are loaded on demand (aka autoloaded)
 - hyperlinked help files in an idiosyncratic markdown organised into tutorials (`teach`), a programmers guide (`help`), reference information (`ref`) and long articles (`doc`)
 - saved images that enable fast start-up for common use cases
 - libraries to customise the development environment
 - and this structure is repeated for different programming languages

This rich capability is delivered not through a tightly organised file structure or some declarative configuration - but through the repeated use of search-paths. In fact it makes use of two types of search-paths, one based on environment variables (e.g. `$popsavepath`, `$popcomppath`) but more commonly list variables (e.g. `popautolist`, `popliblist`, `popuseslist`). These lists are mostly just names of folders but can also be functions that perform dynamic lookup.

(See HELP SEARCH_LISTS for more details)

# $poplocal

Although easy to understand and hack, search-lists are a very unstructured way of providing extensibility. So in addition there is a loose folder structure that we call a _Poplog-tree_. It has roughly the following shape
```
<tree-root>
    auto/    files that correspond to autoloadable variables
    lib/     libraries
    help/    documentation
    teach/   ditto
    ref/     ditto
    doc/     ditto
```
The search-lists are initialised to respect this structure. For example `vedhelplist` includes both `$poplocal/local/help` and `$poplocal/local/teach`. 