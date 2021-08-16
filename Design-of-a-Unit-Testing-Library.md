The main development work of Poplog predates the popularity of unit-testing frameworks. One of the challenges in putting unit testing into Poplog is the absence of any distinct 'compilation' phase in Poplog's workflow and hence no natural place to add testing hooks. Also it should always be possible to compile code that has unit tests without any overhead. This note describes a design that overcomes these challenges.

# uses-unittest TESTS.p

The key idea is to separate unit-tests for a file SOURCE.p into another file (say) TESTS.p. When we compile SOURCE.p the only action taken is to register the link between SOURCE.p and TESTS.p. This link can be allowed to be a many-to-many relationship; no complications arise from this. We can pick up the filename using `popfilename` - if it is false then `uses-unittest` will have no effect (maybe a warning?).

## Defining a unit test

GOT HERE

## Running Unit Test

The TESTS.p files will be compiled from source each time the tests are run. This means that top-level constants get recalculated on each test and subtle compile-time issues are avoided.

## ENTER test [FolderPath] RETURN

To run unit tests inside VED we will use the `ENTER test RETURN` command (i.e. `ved_test()`). This will run the unit tests associated with this source file. To run all tests associated with files in the same parent directory we write `ENTER test .` or all tests that are associated with the grandparent directory we use `ENTER test ..`. 

This will report a green status on the command line. A red status is reported by opening a new write-protected buffer and adding the results there (using `"text"` format).

## Outside of VED

To run unit tests at the top-level the procedure `run_unittests(path: string, format?: word)` can be used. The allowed formats will be `"markdown"`, `"xml"` and `"text"`. The default will be `"text"`. The results are sent to `cucharout`.

# Clearing pre-existing registrations

# pop_debugging

When pop_debugging is `false`, we are very likely to be compiling the code without any intention to use unit tests. If that is the case we do not want to be doing any registrations at all. On the other hand, we might be wanting to unit test the case when pop_debugging is false.

To accommodate that less common case, I propose that registration is controlled an the active variable `pop_unittesting`. 

```
;;; undef means default to pop_debugging.
lvars pop_unittesting_backingstore = undef;

define active pop_unittesting;
    if pop_unittesting_backingstore == undef then pop_debugging
    else pop_unittesting_backingstore
    endif
enddefine;

define updaterof active pop_unittesting( v );
    v -> pop_unittesting_backingstore
enddefine;
```



