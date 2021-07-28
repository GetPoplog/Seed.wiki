# WORK IN PROGRESS

# Alternative to code-planting

We left hanging the question of whether it was possible to "compile" a query-tree into an efficient procedure without using code-planting. Well, it is possible to do quite a good job using ordinary functional programming techniques - we can certainly eliminate all the run-time lookups.

The key idea is that we write a 'compiling' function that translates each part of the tree into a function of type `T -> bool`, where T is the type of `the_record`. This function will decompose and decode the tree at 'compile' time and return closures with those decoded parts.

So our entry-function will be responsible for destructuring and dispatch:
```
define predicateForQueryTree( tree ); lvars tree;
    lvars ( op, L, R ) = tree.dest.dest.hd;
    if op == "and" then
        predicateForAnd( L, R )
    elseif op == "or" then
        predicateForOr( L, R )
    elseif member( op, [ = < > <= >= /= ] ) then
        predicateForComparison( op, L, R )
    else
        mishap( 'Unknown operator', [ ^op ] )
    endif
enddefine;
```

Translating the `and` and `or` is simply a matter of building closures:
```
define predicateForAnd( L, R ); lvars L, R;
    lvars procedure LQ = L.predicateForQueryTree;
    lvars procedure RQ = R.predicateForQueryTree;
    procedure( the_record ); lvars the_record;
        the_record.LQ and the_record.RQ
    endprocedure
enddefine;

define predicateForOr( L, R ); lvars L, R;
    lvars procedure LQ = L.predicateForQueryTree;
    lvars procedure RQ = R.predicateForQueryTree;
    procedure( the_record ); lvars the_record;
        the_record.LQ or the_record.RQ
    endprocedure
enddefine;
```

And all that remains is the comparison:
```
define predicateForComparison( op, P, V ); lvars op, V; lvars procedure P;
    lvars procedure cmp = valof( op );                ;;; decode at 'compile'-time
    procedure( the_record ); lvars the_record;
        cmp( the_record.P, V )
    endprocedure
enddefine;
```

A quick interactive session, using the previously established example shows that it does just what we expect.
```
: lvars qp = predicateForQueryTree( example_tree );
: lvars i; for i in trivial_data do if qp(i) then i => endif endfor;
** 3
** 5
** 7
: 
```

## Efficiency

So how does our pure-procedural version stack up against the code-planting version? 