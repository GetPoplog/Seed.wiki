# Step 3: Labels and Jumps

In this third part, we take a look at how to write conditional code. The underlying model is rather like BASIC or even assembler, where you plant labels in the code-stream and arrange to jump to those labels conditionally or unconditionally. Note that although this is enough to enable you to write loops, there are some extra looping gadgets that are introduced later on, so look out for those.

## Modelling if-then-else-endif

Let's look at how we model an `if E then S1 else S2 endif` expression. We will need to:

 - allocate new labels using `sysNEW_LABEL()` 
 - place them in the code stream with `sysLABEL`
 - conditionally branch using `sysIFNOT(label)`, which jumps to `label` if the top of the stack is `false`
 - and unconditionally branch to a label using `sysGOTO(label)`

Putting these together, we will have code a bit like this. And to temporarily draw a veil over the representation of expressions, we will just assume that `plantCodeFor` is a function that generates code for expressions such as E, S1 and S2. I have added pseudo-assembler comments on the right hand side that hopefully clarify what is happening on the left.
```
lvars else_label = sysNEW_LABEL();
lvars endif_label = sysNEW_LABEL();           
plantCodeFor( E );                            ;;;   E
sysIFNOT( else_label );                       ;;;   IFNOT goto else_label
plantCodeFor( S1 );                           ;;;   S1
sysGOTO( endif_label );                       ;;;   GOTO endif_label
sysLABEL( else_label );                       ;;; else_label:
plantCodeFor( S2 );                           ;;;   S2
sysLABEL( endif_label );                      ;;; endif_label:
```

It is worth noticing that if this was just an `if E then S endif` expression then it would be a bit simpler:
```
lvars endif_label = sysNEW_LABEL();           
plantCodeFor( E );                            ;;;   E
sysIFNOT( else_label );                       ;;;   IFNOT goto else_label
plantCodeFor( S );                            ;;;   S1
sysLABEL( endif_label );                      ;;; endif_label:
```

We can try to capture this by writing a `plantIfThenElse` function, which suppresses the 'else' part if `S2` is `false`.
```
define plantIfThenElse( E, S1, S2 ); lvars E, S1, S2;
    lvars else_label = sysNEW_LABEL();
    lvars endif_label = sysNEW_LABEL();           
    plantCodeFor( E );                            ;;;   E
    sysIFNOT( else_label );                       ;;;   IFNOT goto else_label
    plantCodeFor( S1 );                           ;;;   S1
    if S2 then                                    ;;; 
        sysGOTO( endif_label );                   ;;;   GOTO endif_label
        sysLABEL( else_label );                   ;;; else_label:
        plantCodeFor( S2 );                       ;;;   S2
    endif;                                        ;;; 
    sysLABEL( endif_label );                      ;;; endif_label:
enddefine;
```


## Short-circuit logic



## Example: compiling a query-tree
