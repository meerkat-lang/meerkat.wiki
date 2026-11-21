# How Meerkat could facilitate DevOps
## Ideas already implemented or in the plan
* Static typechecking of services across a distributed system (OpenAPI/Swagger/Postman)
* Unit testing for services (JUnit)
* Continuous deployment via in-place updates

## Potential future ideas
* Container orchestration: provisioning, scaling, self-healing, load balancing (Kubernetes)
* Observability
  * Do cool things in the repl and/or build your own monitoring infra (Prometheus/Grafana)
    * Logging
    * SLA monitoring & recovery when violated
    * Move between nodes in a DVM
  * Applies to security too
* Infrastructure as Code (Terraform, Ansible)
* Chaos engineering and failure recovery mechanisms
* Distributed Virtual Machines (encompassing much of DevSecOps)
  * Monitor and limit resource use - CPU, memory, disk, network
  * Think about scoping more.  Perhaps each machine should have its own scope?  Then two services with the same name could co-exist on different machines, as long as there weren't two on the same machine (renaming imports could allow them to be used across machines).
* Integration testing, staging (e.g. load testing)
  * e.g. should test a code update before deploying it into production
* Specifications - for assertions, proof, and property-based testing
* SecureDevOps
  * Automatic patching of third-party components when vulnerabilities are discovered
  * Information flow types to protect security and confidentiality of data
  * Mechanisms to manage denial of service attacks
  * Encryption at rest and in motion
  * Authentication between DVMs, of clients connecting to a DVM, and of sysadmins and developers
  * Authorization policy for foreign DVMs, clients, and DVM sysadmins/developers
  * Enforce communication patterns between services (guards against maliciously updated services)
  * Sanitization / safe integration of data into a template - e.g. as in Wyvern, but info flow helps too
  * Express and enforce policies to limit location of data storage

