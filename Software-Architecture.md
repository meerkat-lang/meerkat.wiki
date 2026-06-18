# Architectural Drivers

 * Live programming.  Inspired by Bret Victor: "Creators need an immediate connection to what they create...when you're making something, if you make a change, or you make a decision, you need to see the effect of that immediately. There can't be a delay, and there can't be anything hidden." (from "Inventing on Principle")
 * Eventual support for disconnected operation --> a full-fledged Meerkat runtime should be executable in the browser on the client

# Component and Connector Architecture

Meerkat enables developers to seamlessly write, deploy, and update distributed reactive applications.  Applications are made up of Services that run on distributed Systems operated by discrete organizations and made up of one or more computation Nodes.

## System

In version 1.0 of Meerkat, all nodes are part of a single implicit distributed System.  In later versions of the platform, a Meerkat System will be made up of a number of Nodes that are mutually trusting and are operated together by a single organization, and communication across Systems will rely on to-be-designed authentication and authorization mechanisms.

## Node

A Node corresponds to an operating system process running on a machine.  It is the locus of computation of Meerkat.

In version 1.0 of Meerkat, two versions of Nodes will be supported: Client Nodes that provide a browser-based HTML GUI, and Server Nodes that provide flexible communication--necessary since code in a browser web page can only talk directly to the web page's origin.  Both kinds of Nodes provide the same core functionality, and indeed the communication limitation of the browser is not visible to code running in the Client Node as the server transparently forwards communication to other Nodes.

Server Nodes are run as an executable program and provide a REPL for execution and a web server for serving Clients.  The REPL supports service definition and instantiation, testing, expression evaluation and monitoring, command execution, Client definition, and connection to services running on other machines.

Client Nodes are created when a Server Node defines a Client at a particular address, and the user directs the browser to that address.  The Client Node consists of a web page with an embedded WebAssembly (WASM) executable.  The WASM executable communicates with the Server Node it came from (and via forwarding by that Server, other Nodes) and is responsible for displaying a GUI via the DOM.  The WASM executable is a Meerkat runtime that instantiates a single service, passing it initialization parameters that may include references to other services running in the system.  The service must have a `def ui` of type HTML that is used to display the web page.

We will eventually provide a way to package up a client node as a WebView so it can run as a standalone application on a mobile device.  This packaging would include the address of any Services it needs to connect to, but some applications may be self-contained and not require external connections.

A node has an address that can be used to send messages to it.  For server nodes this is an IP address and port.  For client nodes it is the address of the server node plus a unique client identifier.

### Node architecture

A node contains a single Manager that coordinates execution, interaction with the user, and interaction with the network.  The manager is triggered asynchronously to do things by either receiving a command from the user (e.g. a REPL command on the server, or a UI event on the client) or a network message.  The manager acquires locks, executes commands and expressions using the Meerkat interpreter, and sends messages to the UI and to other managers via the network.

As the runtime is asynchronous, we implement it on the `tokio` framework.  On the browser this is necessarily single-threaded.  On the client it may be multithreaded, as the REPL maybe easiest to implement with a dedicated thread (e.g. as recommended by the [tokio stdin docs](https://docs.rs/tokio/latest/tokio/io/struct.Stdin.html)).

Since both the UI and the network need to trigger the manager, the manager is shared.  The "rust way" to handle this is with asynchronous messaging, and while we could use channels, the cleanest approach is likely to use an actor framework, since actors are built for this scenario.  We are using the `Kameo` actor framework as it has been used by the team in prototyping and seems well-designed, and it appears to be compatible with wasm.  As an alternative, [`xtra`](https://github.com/Restioson/xtra) can run on wasm, and can use asynchronous runtimes other than tokio.  Other possibilities include [theater](https://docs.rs/theater/latest/theater/) or [troupe](https://github.com/TylerBloom/troupe); some comparisons are [here](https://tqwewe.com/blog/comparing-rust-actor-libraries/).

The browser UI consists of a HTML interface built in Meerkat.  There will be the possibility to write declarative HTML within Meerkat and embed Meerkat expressions and actions.  The UI is automatically updated when definitions referenced in the HTML UI are updated; the Manager simply notifies the UI that the DOM has changed and provides updated information.  When the user clicks a button or makes other changes to the UI, actions are executed by passing them to the manager.

The client UI is a REPL that executes in its own thread.  It includes a parser.  It reads input from the command line (blocking), parses it, sends a message to the manager for execution, and waits for a reply.  It then prints out the response.

The networking subsystem forwards messages from one manager to another.  It abstracts the networking communication between clients and servers, giving the developer the impression that any node can talk to any other node (though in practice, communication from browsers will always be routed through the websocket connection to their server).  We are investigating using [libp2p](https://libp2p.io/), with [circuit relays](https://libp2p.io/guides/circuit-relay/) used to allow transparent communication between nodes.

Architecturally, a Client Node has three actors: one for the network (sending and receiving messages), one for the UI (propagating updates to the UI, signaling actions back to the manager) and one for the manager (executing code in response to UI or network events).

Architecturally, a Server Node has three actors: one for the network (sending and receiving messages), one for the REPL (propagating updates to the REPL, sending REPL commands to the manager) and one for the manager (executing code in response to REPL or network events).  The server node may also execute files passed in via a command-line option; this is done by the REPL actor before opening the REPL for commands.


Questions:
 * Is the `tokio`/`kameo` technology choice feasible?  If not, what are alternatives?



## Runtime

A runtime is an interpreter for Meerkat.  It is used to execute Meerkat code in server and client nodes.

### AST

The AST is a straightforward representation of a Rust tree.  AST elements are mutable as this aids in efficiency and clean code in some cases.

### Interpreter

The main interpreter is actually a partial evaluator, implemented as a tree traversal.  The inputs are an AST and an environment.  The environment consists of:
 * Locally bound variables and their values
 * var/defs that have known values (e.g. because they are local, or because they have already been read-locked and read)
 * var/defs that are write- or update-locked (update locking TBD)

The outputs are:
 * A modified AST, reflecting the result of partial evaluation.  We return a AST rather than modifying a borrowed argument as borrowing can be messy in this setting.  The owned input argument can be returned in modified form, or a new AST can be returned.
 * lock requests (the applicable var/def, along with read, write, or update - if "update" is needed)
 * Writes, expressed as variable/value pairs
 * Code updates (TBD)

The lock requests, written variables, and code updates are captured by the environment, as a side effect.  If the set of lock requests is empty, the output AST should be a value (possibly unit, if we were not evaluating an expression).  Otherwise, it is a partially-reduced abstract syntax tree.

This interface suffices for both expression evaluation, action evaluation, and code updates.

## Service

In version 1.0 of Meerkat, a Service runs on a single Node.  Later versions of the platform will support Services that are replicated across nodes for reliability and scalability purposes.  Services consist of variables and definitions.  The definitions (and variable initializations) may depend on other definitions and variables, including those defined by other services.  A service has a unique address, which in Meerkat 1.0 is a name together with the address of the Node it executes on.

## Connector

The Meerkat language has no notion of connection or connector; the only distributed constructs it knows about are
 * client definitions, which implicitly create a URI that browsers can connect to in order to instantiate a client
 * service references, which can be created from a string with an `address` primitive and from there can be passed from one service to another

Client definitions are supported by a HTTP server embedded in server nodes, which serve a web page that has the client service embedded in it.  Further communications between the client and the outside world are tunneled over a WebSocket to the server.  The server node forwards any communications with non-local services onward.

Logically communications between nodes consist of transactions and propagations.  A transaction involves reading and/or writing variables or updating code.  It runs via 2-phase commit with locking.  We lock each variable and definition used in a transaction, using wait-die or wound-wait to avoid deadlocks (probably whichever is simpler to implement, as [it is not clear](https://www.cs.emory.edu/~cheung/Courses/554/Syllabus/8-recv+serial/deadlock-compare.html) which performs better in general).  Transactions that die due to deadlock are automatically retried until they succeed.  A transaction may abort if a code update makes the transaction invalid (e.g. the transaction code no longer type checks).  The initiator of a transaction is notified when the transaction succeeds or fails.  Eventually we plan to support timeouts; a timeout would notify the initiator and attempt to cancel the transaction, but the is best-effort as there is a race between the timeout and completion of the transaction.

Propagations send information from a variable or definition that has been updated to other definitions that depend on it.  Update propagation uses the [Historiographer](https://dl.acm.org/doi/10.1145/3618305.3623597) algorithm to ensure glitch freedom.  See the protocol definition (to be written) for details.

At the implementation level, communication between nodes happens via asynchronous messages addressed to individual nodes.

# Module Architecture

Here we discuss the modular architecture of Meerkat, focusing for now on server nodes.

## Rust Package and Module Structure

* meerkat - package for all the components that are specific to the meerkat server / repl 
  * main - command-line parsing, creation of the server components, starting the repl
* meerkat-browser - all components specific to the browser client (TBD for now)
* meerkat-lib - all the components that are shared between server and client nodes
  * repl - a read-eval-print loop that communicates with the manager to execute expressions and commands
  * runtime - the core Meerkat runtime
    * ast - the AST for Meerkat
    * interpreter - the Meerkat interpreter
    * parser - the parser
  * semantic_analysis - the semantic analysis components of Meerkat, including the type checker
  * manager - actor that handles transactions, propagations, and IO, and controls execution of meerkat code via the runtime
  * net - networking infrastructure and an actor that abstracts the details of the networking layer

# Execution

Here we trace execution through the [Meerkat 1.0 example program](https://github.com/meerkat-lang/meerkat/wiki/Requirements#meerkat-10-example).

# Unanswered Questions and TODOs

* How does type checking work across multiple machines--especially with respect to updates?
* How does execution of a sample program trace through this architecture?
* What are the right technology choices, especially for distributed system messaging and (perhaps) an actor framework?
  * Eureka for discovery?
* Document more rationale
* What are the details of the distributed protocols?
* What do the module interfaces look like?
* What is the model for coordinating with the JavaScript event loop in WASM?  How do we ensure that all needed asynchronous computation has happened before we update the UI?