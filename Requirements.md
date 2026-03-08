# Feature list for Meerkat 1.0
 * server node executable
 * script execution via command line parameter of server executable
 * service definition
 * vars and defs
 * do, actions, and assignments
 * code updates
 * expressions: variables (local, var, def, and service references), address constructor, int constants, addition, function definition and call, new, field access, equality, greater than
 * comments
 * let (in scripts)
 * tests and asserts
 * parsing and type checking
 * watch
 * third class services - don't need first/second class for now.  Instead of multiple instantiations, we'll eventually have replicated services
 * some way to type remote service access (either "type" declarations and structural subtyping, or type "dynamic")
   * Joao: when we connect to a machine, we could assert a signature - then we have separate typechecking
 * Need a way to also test code updates that change types
 * consider `open` instead of `update` for updating code inside a service

# Meerkat 1.0 Example

Here's a pair of programs (and ways of invoking them) that illustrate the features above.

## The first program

We run the first program with a command line prompt like this:

    meerkat --repl program1.mkt


    meerkat --test program1.mkt

This runs the program `program1.mkt` and afterward continues to serve any services, while providing a REPL.  The `--test` argument can be used to specifies `program1.mkt` should be executed for testing purposes and then terminate.  If you execute `meerkat` without any arguments, you just get a REPL.

Alternative: `meerkat` as daemon and `meerkati` as interactive REPL that connects to the daemon?

The text of `program1.mkt` is as follows

```
service s1 {
    var x = 0;
    pub def inc_x = action { x = x + 1; };
    pub def y = x + 1;
}

@test(s1) {
    assert(x > -1);
    assert(y==1);
    do action { x = x + 1; };
    do inc_x;
    assert(x > 0);
    assert(y==3);
}

s1.y;                   // prints 1
do s1.inc_x;
s1.y;                   // prints 2
```

The program will print the following:

```
Meerkat runtime listening at <<url>>
s1 test succeeded
1
2
````

## The second program

This program is run similarly to the first program.  The text is as follows:

```
let m1:machine = new Address("machine1.example.com:8100");

interface Service1 {
    pub def inc_x: Action
    pub def y: Int32
}

import m1.s1:Service1

s1.y;                   // prints 2
do s1.inc_x;
s1.y;                   // prints 3

service s2 {
    pub def z = s1.y * 2;
}

watch s2.z;             // prints "s2.z = 6"
do s1.inc_x;            // prints "s2.z = 8"
update s1 {
  def y = x + 5
}
```

The program will print the following:

```
Meerkat runtime listening at <<url>>
2
3
s2.z = 6
s2.z = 8
update succeeded
s2.z = 16
```

### To think about
 * make the program statically type checkable based on a locally declared interface, then verify the structure or version of the interface when connecting to the other machine - the machines must use the same version of the interface.  See https://arxiv.org/abs/2002.06185  If we do this, though, how do we name an implementation type to update it, and how/when is the update type checked?
 * what happens when we change a service definition in ways that break existing code?  See paper above for this too.
 * how does this work when we have several Meerkat virtual machines interacting, which do not fully trust each other?  A Meerkat virtual machine is a large scale distributed system; a set of interacting Meerkat virtual machines is an Ultra Large Scale System.  See https://www.sei.cmu.edu/documents/1302/2006_014_001_635801.pdf
 * in addition to lambdas, consider adding definitions that are natively functions.  the idea is that while a lambda is just loaded by the client (and run there if need be), invoking a definition function moves computation to the function location.  The client can subscribe to a definition function with certain parameters, and will be updated whenever the function result changes.  The alternative: have the runtime decide where things execute, to optimize performance (constrained eventually by security), instead of leaving it in the developers hands. Another possibility: any function invocation moves execution to the location of the argument?  No, this last approach is bad, doesn't work for lambdas.