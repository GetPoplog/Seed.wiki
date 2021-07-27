One of Poplog's most powerful features is the ability to generate procedures on-the-fly using a Builder design pattern. What makes this so effective as a technique is that the "code-planting" methods are directly related to Poplog's elegant abstract machine and, behind the scenes, the code is compiled directly to machine code. The result is a very practical tradeoff between readability and efficiency.

# Step 1: Getting Started

So let's get started with a very basic example. Let's use code-planting to generate a procedure that duplicates the top item on the stack. If we were to write the code in Pop-11 by hand, then we would probably write something like this:
```
procedure( x ); lvars x; 
    x, x
endprocedure;
```

The core of what we need looks like this - and it is fairly easy to follow.
```
sysPROCEDURE( false, 1 );       ;;; false means no name (props) and it takes 1 argument.
sysLVARS( "x", 0 );             ;;; declare an lvar -x-
sysPOP( "x" );                  ;;; and pop the top value of the stack into -x-
sysPUSH( "x" );                 ;;; push -x- onto the stack
sysPUSH( "x" );                 ;;; and again
sysENDPROCEDURE() -> result;
```

But this isn't an ordinary Builder pattern as these code-planting methods operate on hidden variables. And we gain access to these by operating inside a context-setting function called sysCOMPILE and we cause the generated code to be executed with sysEXECUTE(). So our actual code needs to be wrapped up like this:
```
define create_proc();
    sysCOMPILE(                             ;;; sysCOMPILE localises the hidden variables and calls the procedure
        procedure();
            sysPROCEDURE( false, 1 );       ;;; false means no name (props) and it takes 1 argument.
            sysLVARS( "x", 0 );             ;;; declare an lvar -x-
            sysPOP( "x" );                  ;;; and set it to the top value of the stack
            sysPUSH( "x" );                 ;;; push -x- onto the stack
            sysPUSH( "x" );                 ;;; and again
            lvars p = sysENDPROCEDURE();
            sysPUSHQ( p );                  ;;; push the newly built procedure-record onto the stack
            sysEXECUTE();                   ;;; and run the code that has been generated
        endprocedure
    )
enddefine;
```

As you can see, code-planting is quite verbose but easy enough to follow. Let's see what happens when we use our procedure. 
```
: create_proc()( 999 ) =>
** 999 999
: 
```
And so it worked exactly as hoped for.
