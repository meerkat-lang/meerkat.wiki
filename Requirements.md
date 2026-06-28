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
 * sequences, range literals, and statement loops (for benchmarking)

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

## Execution location

We would like to allow the programmer to control where execution happens.  For some statements and expressions, there is only one answer: reads and writes to service variables must take place within the service where the variable is stored.  Other statements and expressions can in principle be executed anywhere.  However, some choices are better than others.  If we execute a sequence of statements within service s1 but each statement reads or writes a variable in service s2, we will be sending messages back and forth between the services for each statement.  It would be better to execute all the statements in service s2.  In the long term, we could write code that optimizes execution location.  In the short term, a simpler approach (and one that is more compatible with reasoning about security, reliability, and performance) is to allow programmers to control it.  Here's a mechanism to do so.

1. Execution starts when a service is initialized or when an action is triggered.  Either way, it begins in the service that is being initialized or where the triggering event occurred.

2. By default, execution continues within the same service.

3. When an action is executed, location of execution moves to the service where that action was defined.  This is good for locality, since actions typically read and write variables from the local service.  In fact, in the current design, actions can _only_ write to local variables, not to remote variables.

4. When a variable defined in another service is read, that executes on the service where the variable is defined; then execution proceeds wherever it was running before.

5. Programmers can control the location of execution using special forms of def and action.  These forms are declared at the top level of an interface, and include a possibly-empty list of parameters.  This form of def and action can only be used with a call.  When the call is executed, instead of loading the def or action from the source service, execution moves to the location of the def or action and proceeds to execute the special form. When the def or action has been executed fully, execution returns to the caller.  This can be used to avoid round trips that would exist under the rules above.

In the following, `f` and `a` are examples of the special forms of def and action:
```
var y = 5;
def f(x) = x + y;
action a(x) {
    y = y * x;
}
```

The following members of a service compute the same result as those above, but do not use the special form and so do not affect the location of execution:

```
var y = 5;
def f = fn x => x + y;
def a = fn x => action {
    y = y * x;
}
```

In either case, client code may be the same.  Assume the definitions above were in a service `s1`:

```
s1.a(s1.f(3))
```

When the special forms are used, this will execute locally, then will jump to s1 to execute f, then returns to the local scope, then jumps to s1 again to execute a.  When the special forms are not used, execution starts locally, does lookups of f and a and y, then jumps to s1 to execute a.  So without the special forms, there are 4 round trips, whereas with the special forms there are only two round trips.

## Web clients

Web clients will be supported via the following mechanism.  An HTML file is defined that loads a WASM-based browser client and runs it, passing the name of a service class as a parameter.  The browser client connects to the server via libp2p over WebSockets and requests the service class by name.  The server returns the current code for that service class.  The client instantiates the service class and initializes it; it must define a `def html` of type `HTML`.  Whenever the `html` def is updated, the client updates the DOM with the contents of the def.  The following two services illustrate the idea:

```
// counter.mkt - runs on server
service counter {
   pub var count = 0;
   pub def inc = action { count = count + 1; };
}

// WebClientDemo.mkt - will run on client
import counter;

service webClient {
   pub def html = (<p>The count is {count}.</p>);
   def count = counter.count;
}
```

The new programming language constructs above are:
 * html constants.  These are triggered by parsing a `(` followed by optional whitespace and then a `<`.  They continue until a matching `)` is found (ignoring open/close parenthesis pairs).
 * Inline code within an html constant, delimited by matching `{}`

The implementation of the above will require
 * A wasm client build
 * An HTML file with embedded (or imported) JavaScript to wrap the wasm client
 * An HTTP server to serve the HTML, JavaScript, and wasm client (could be off the shelf, e.g. Apache or python's build-in web server)
 * Extension of the `meerkat` server to listen for WebSocket connections over libp2p, and respond to requests for code

The code can be tested by running `counter` on a meerkat server, spinning up a web browser pointed to the URL that serves the HTML file, and then invoking the `counter.inc` action from the REPL on a meerkat server.  The displayed counter value should update on the web browser each time the action is invoked.

The above example could be extended with a button that is bound to an action which increments the counter; then if we connect via two web browsers, they would see each others' increments.

## Benchmarking support

To run simple benchmarks, Meerkat should support loops.  We plan to eventually support for loops over a sequence, so we'll support lists, list types, list literals, and integer range literals.  The following example shows the usage:

```
let range : int list = 0..10
for x in range {
    do action { svc.add(x); }
}
```

Here the range literal `0..10` evaluates to a list of the numbers from 0 to 9, so that the lower bound is inclusive but the upper bound is exclusive.    The arguments of range literals can be any expression.  The `..` operator has a precedence level just under `+`.  A range can be represented as a special range object inside the compiler even after evaluation, but it should be behave identically to a literal list.

The type `int list` denotes a list of integers; other types can be used in place of `int` to create other sorts of lists.

List literals are also supported, so that `0..10` is equivalent to `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`.

The `for` statement will execute once for each element of the argument list (`range` in the example above) so the example for loop will execute 10 times.  The variable will be bound to one element of the argument list for each iteration, in order.  The for loop will execute in a transaction if it is part of a transactional context, otherwise not.  If the above lines are entered into the REPL, then `svc.add(...)` will be called with the numbers 0 to 9 in sequence, with each call to `add` in its own transaction.

### To think about
 * make the program statically type checkable based on a locally declared interface, then verify the structure or version of the interface when connecting to the other machine - the machines must use the same version of the interface.  See https://arxiv.org/abs/2002.06185  If we do this, though, how do we name an implementation type to update it, and how/when is the update type checked?
 * what happens when we change a service definition in ways that break existing code?  See paper above for this too.
 * how does this work when we have several Meerkat virtual machines interacting, which do not fully trust each other?  A Meerkat virtual machine is a large scale distributed system; a set of interacting Meerkat virtual machines is an Ultra Large Scale System.  See https://www.sei.cmu.edu/documents/1302/2006_014_001_635801.pdf
 * in addition to lambdas, consider adding definitions that are natively functions.  the idea is that while a lambda is just loaded by the client (and run there if need be), invoking a definition function moves computation to the function location.  The client can subscribe to a definition function with certain parameters, and will be updated whenever the function result changes.  The alternative: have the runtime decide where things execute, to optimize performance (constrained eventually by security), instead of leaving it in the developers hands. Another possibility: any function invocation moves execution to the location of the argument?  No, this last approach is bad, doesn't work for lambdas.