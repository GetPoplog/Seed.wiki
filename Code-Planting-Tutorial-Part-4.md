# Work in Progress - Sorry!

# Step 4: Short-circuit logic

The `and` and `or` operators are directly implemented by the code-planting procedures `sysAND` and `sysOR`. This is a nice convenience that saves us from inefficient pushing and popping from variables. The formal descriptions of these procedures is quite hard to follow though and I won't list them here. However their usage is very simple and the best way to understand them. This is how to implement `E1 and E2`:
```
lvars done_label = sysNEW_LABEL();
plantCodeFor( E1 );                           ;;;   E1
sysAND( done_label );                         ;;;   AND on false goto done_label
plantCodeFor( E2 );                           ;;;   E2
sysLABEL( done_label );                       ;;; done_label:
```

And it's just as easy to implement `E1 or E2`:
```
lvars done_label = sysNEW_LABEL();
plantCodeFor( E1 );                           ;;;   E1
sysOR( done_label );                          ;;;   OR on true goto done_label
plantCodeFor( E2 );                           ;;;   E2
sysLABEL( done_label );                       ;;; done_label:
```

## Example: Compiling a query-tree

At this point we're ready to take on a more challenging example and one that's more realistic in terms of when we use code-planting. The scenario that we will develop is a _query-tree_. This particular scenario crops up quite often in the kind of web-applications that I have worked on over the past ten years, where an administrator can configure a complex data filter on a table of records involving and/or/not and various comparisons.e