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
 * are services first class?   or perhaps second class, i.e. can be passed around but not stored in data structures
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
service Service1 {
    var x = 0;
    pub def inc_x = action { x = x + 1 }
    pub def y = x + 1;
}

@test(Service1) {
    assert(x > -1);
    assert(y==1);
    do action { x = x + 1; };
    do inc_x;
    assert(x > 0);
    assert(y==3);
    do inc_x_by(3);
    assert(y==6);
}

let s1 = new Service1();

s1.y;                   // prints 1
do s1.inc_x;
s1.y;                   // prints 2
```

The program will print the following:

```
Meerkat runtime listening at <<url>>
Service1 test succeeded
s1: Service1
1
2
````

## The second program

This program is run similarly to the first program.  The text is as follows:

```
let m1:machine = new Address("machine1.example.com:8100");

import m1.Service1

let s1:Service1 = m1.s1

s1.y;                   // prints 2
do s1.inc_x;
s1.y;                   // prints 3

service Service2(s) {
    pub def z = s.y * 2;
}

let s2 = Service2(s1);
watch s2.z;             // prints "s2.z = 6"
do s1.inc_x;            // prints "s2.z = 8"
update Service1 {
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
 * make the program statically typecheckable based on a locally declared interface, then verify the structure or version of the interface when connecting to the other machine - the machines must use the same version of the interface.  See https://arxiv.org/abs/2002.06185
 * what happens when we change a service definition in ways that break existing code?
 * how does this work when we have several Meerkat virtual machines interacting, which do not fully trust each other?  A Meerkat virtual machine is a large scale distributed system; a set of interacting Meerkat virtual machines is an Ultra Large Scale System.  See https://www.sei.cmu.edu/documents/1302/2006_014_001_635801.pdf