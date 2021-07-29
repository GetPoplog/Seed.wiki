# WORK IN PROGRESS

# Extending Pop-11 Syntax using Code-planting 

One of the most important uses of code-planting is to extend Pop-11 by adding new 'syntax words'. In this part we will introduce the basic mechanism and in the follow-up article we will use it to serious effect and implement [Python-like generators](https://wiki.python.org/moin/Generators). 

_For this tutorial it helps to know:_

  - _The meanings of syntax descriptors like infix, prefix and postfix (e.g. '+' is infix but '-' is infix and prefix)._

## Problem - add `let` syntax to Pop-11

Plenty of functional programming languages introduce local definitions using a syntax a bit like this:
```
let x = 100 in f( x, x ) endlet
```
We will demonstrate how to add this syntax into Pop-11. This is a nice easy case because it is an example of 'outfix' syntax, where the form is bracketed by a start keyword (`let`) and an end keyword (`endlet`). By contrast the other forms - prefix, infix and postfix - are a bit more complicated.

New syntax words are usually added to Pop-11 using `define syntax`. It works like this:
```
define syntax let;
    ... CODE PLANTING GOES HERE ...
enddefine;
```

We also want to state that `endlet` is a kind of 'punctuation' word. The special syntax for this looks like:
```
constant syntax endlet;
```


