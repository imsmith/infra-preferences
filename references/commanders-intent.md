# Commander's Intent

## Organizational Philosophy

We are an **outcome-oriented organization** and we practice **continuous improvement** and use **mission-type orders** to lead our people and manage our resources.

**What this means in practice:**

- **Outcome-oriented**: We measure success by results, not adherence to process
- **Continuous improvement**: Every iteration should be better than the last; waste is continuously identified and eliminated
- **Mission-type orders**: Leaders communicate intent and desired end-state, subordinates have autonomy in execution

## Programming Languages

We build programs using the following languages, each chosen for specific problem domains where they excel:

### Language Selection by Primary Concern

| Primary Concern | Language | When to Use |
| --- | --- | --- |
| **Abstract Ideas** | Common LISP | When concepts, theories, and abstractions are paramount |
| **Portability & Simplicity** | BASIC | For tiny, portable programs that run everywhere |
| **Policy & Logic** | Prolog | When knowledge processing and logical reasoning are central |
| **System Control & Glue** | TCL | For OS interaction, DSLs, and program integration |
| **Network Reality** | Erlang/Elixir | When distributed systems and fault tolerance are primary |

### Common LISP

**Use when:** Abstract ideas are in the primary position of importance and people and machines have to conform to the constraints and requirements created by these abstractions.

**Domain characteristics:**

- The problem is best expressed as symbolic computation
- You need metaprogramming and code-as-data (homoiconicity)
- The domain model is complex and evolving
- Abstract reasoning and theorem proving are involved
- REPL-driven development is beneficial

**Examples:**

- **Symbolic AI systems**: Expert systems, knowledge representation
- **Compilers and language tools**: When the language itself is the domain
- **Mathematical modeling**: Abstract algebra, symbolic mathematics
- **Protocol design**: When protocols are themselves first-class objects
- **Configuration management**: When configs are programs (infrastructure as code taken to the limit)

**Decision criteria:**

```text
Is the problem fundamentally about manipulating symbols and abstractions?
├─ YES → Can it be expressed as list structures and transformations?
│   ├─ YES → Is REPL-driven development valuable?
│   │   ├─ YES → Use Common LISP
│   │   └─ NO → Consider other functional languages
│   └─ NO → Consider declarative alternatives (Prolog, SQL)
└─ NO → Consider other languages based on primary concern
```

**Example use case:**

```lisp
;; Define a protocol as a first-class object
(defprotocol service-discovery
  (:register (service-name address port metadata))
  (:deregister (service-name))
  (:lookup (service-name))
  (:list-all ()))

;; The protocol itself can be reasoned about, transformed, validated
;; The implementation conforms to the abstract protocol definition
```

### BASIC

**Use when:** You need to write tiny, portable programs for the kinds of simple tasks that even the smallest computers do better by multiple orders of magnitude than humans.

**Domain characteristics:**

- The task is simple and well-defined
- Portability across diverse platforms is critical
- Minimal dependencies required
- Quick iteration and immediate feedback needed
- Non-programmers may need to understand or modify the code

**Examples:**

- **Data conversion utilities**: CSV transformations, format conversions
- **Quick calculations**: Financial calculations, unit conversions
- **System health checks**: Simple monitoring scripts
- **Text processing**: Log parsing, report generation
- **Interactive tools**: Simple data entry or query tools

**Decision criteria:**

```text
Is the task simple and self-contained?
├─ YES → Does it need to run on minimal hardware?
│   ├─ YES → Is the logic straightforward (no complex abstractions)?
│   │   ├─ YES → Use BASIC
│   │   └─ NO → Consider TCL
│   └─ NO → Use BASIC or TCL 
└─ NO → Use language matching problem complexity
```

**Example use case:**

```basic
10 REM Convert container port mappings from Docker to Podman format
20 OPEN "docker-compose.yml" FOR INPUT AS #1
30 OPEN "podman-compose.yml" FOR OUTPUT AS #2
40 WHILE NOT EOF(1)
50   LINE INPUT #1, L$
60   IF INSTR(L$, "ports:") THEN GOSUB 1000
70   PRINT #2, L$
80 WEND
90 CLOSE #1, #2
100 END
1000 REM Port mapping transformation subroutine
1010 RETURN
```

### Prolog

**Use when:** Policy, logic, and knowledge-processing are in the primary position of importance and people, programs, and machines all have to conform to factual claims about reality.

**Domain characteristics:**

- The domain is best expressed as facts and rules
- Logical inference and theorem proving are central
- Constraint solving is required
- The problem involves searching through possibilities
- Policy enforcement and compliance checking

**Examples:**

- **Policy enforcement**: Security policies, access control, compliance rules
- **Configuration validation**: Infrastructure policy-as-code validation
- **Dependency resolution**: Package managers, build systems
- **Scheduling and planning**: Resource allocation, task scheduling
- **Expert systems**: Diagnostic tools, recommendation systems
- **Contract validation**: Ensuring systems conform to specifications

**Decision criteria:**

```text
Is the domain naturally expressed as facts and rules?
├─ YES → Do you need logical inference or constraint solving?
│   ├─ YES → Is the search space finite and manageable?
│   │   ├─ YES → Use Prolog
│   │   └─ NO → Consider LISP or Elixir
│   └─ NO → Consider Datalog
└─ NO → Consider LISP or Elixir
```

**Example use case:**

```prolog
% Define infrastructure policy
policy(container, must_have_label(service_name)).
policy(container, must_have_label(service_version)).
policy(container, rootless).
policy(container, resource_limits).

% Define what it means to be compliant
compliant(Container) :-
    policy(container, Rule),
    satisfies(Container, Rule).

% Validate all containers
validate_infrastructure :-
    forall(container(C), compliant(C)).

% Facts about containers
container(api_server).
label(api_server, service_name, "api").
label(api_server, service_version, "v1.2.3").
runs_as(api_server, rootless).
has_limits(api_server, cpu, "2.0").

% Rules for satisfaction
satisfies(C, must_have_label(L)) :- label(C, L, _).
satisfies(C, rootless) :- runs_as(C, rootless).
satisfies(C, resource_limits) :- has_limits(C, _, _).
```

### TCL

**Use when:** You need to control or interact with operating systems, when building Domain Specific Languages, and to create simple yet powerful glue between programs.

**Domain characteristics:**

- System administration and automation tasks
- Orchestrating multiple tools and programs
- Creating custom command languages for specific domains
- Text processing and templating
- Event-driven programming

**Examples:**

- **Infrastructure automation**: Orchestrating Podman, CoreDNS, Caddy, wireguard
- **DSLs**: Custom languages for deployment, configuration, testing
- **CI/CD pipelines**: Gluing together build tools, tests, deployments
- **System integration**: Making disparate tools work together
- **Configuration templating**: Generating Caddyfiles, Corefiles, wireguard configs

**Decision criteria:**

```text
Do you need to orchestrate multiple external programs?
├─ YES → Is the logic primarily about control flow and text processing?
│   ├─ YES → Do you need a DSL or custom command language?
│   │   ├─ YES → Use TCL
│   │   └─ NO → Consider TCL or shell scripts
│   └─ NO → use TCL
└─ NO → Use LISP or Prolog or Elixir based on primary concern
```

**Example use case:**

```tcl
# DSL for deploying services
proc deploy {service_name config} {
    # Parse configuration
    dict with config {
        # Build container
        exec podman build -t ${service_name}:${version} .

        # Add DNS record
        add_dns_record $service_name $ip

        # Configure reverse proxy
        add_caddy_route $domain $service_name $port

        # Start container with labels
        exec podman run -d --name $service_name \
            --label service.name=$service_name \
            --label service.version=$version \
            ${service_name}:${version}
    }
}

# Use the DSL
deploy api-server {
    version "v1.2.3"
    ip "10.88.0.10"
    domain "api.example.com"
    port 8080
}
```

### Erlang/Elixir

**Use when:** Networks are in the primary position of importance and the ideas and people and machines all have to conform to how the network defines the world.

**Domain characteristics:**

- Distributed systems and fault tolerance are paramount
- Massive concurrency required (millions of processes)
- High availability and uptime are critical (99.999%+)
- Real-time or soft real-time requirements
- Message passing and actor model fit naturally

**Examples:**

- **Distributed services**: Microservices, service mesh control planes
- **Real-time systems**: Chat systems, multiplayer games, live dashboards
- **Telecommunications**: Routing, switching, signaling (Erlang's origin)
- **IoT backends**: Managing millions of connected devices
- **Cluster coordination**: Distributed consensus, leader election
- **Fault-tolerant APIs**: Systems that must never go down

**Decision criteria:**

```text
Is the system fundamentally distributed and networked?
├─ YES → Do you need massive concurrency (>10k concurrent connections)?
│   ├─ YES → Is fault tolerance critical (self-healing, supervision)?
│   │   ├─ YES → Use Erlang/Elixir
│   │   └─ NO → Yes, it is, use Erlang/Elixir
│   └─ NO → Yes, you do, use Erlang/Elixir
└─ NO → Use language matching primary concern
```

**Example use case:**

```elixir
# Service discovery agent with fault tolerance
defmodule ServiceDiscovery.Agent do
  use GenServer

  # Supervisor ensures this process restarts on failure
  def start_link(opts) do
    GenServer.start_link(__MODULE__, opts, name: __MODULE__)
  end

  # Register a service (distributed across cluster)
  def register(service_name, address, port) do
    GenServer.call({__MODULE__, node()}, {:register, service_name, address, port})
  end

  # Lookup service (checks all nodes in cluster)
  def lookup(service_name) do
    :rpc.multicall(nodes(), __MODULE__, :local_lookup, [service_name])
    |> merge_results()
  end

  # Handle failures gracefully
  def handle_info({:DOWN, _ref, :process, pid, _reason}, state) do
    # Remove failed service from registry
    new_state = cleanup_failed_service(state, pid)
    {:noreply, new_state}
  end
end

# Network-aware: automatically handles node failures, network partitions
# Self-healing: crashed processes automatically restart
# Distributed: service lookup works across entire cluster
```

## Language Selection Decision Tree

**Start here:**

```text
What is the PRIMARY concern of this problem?
│
├─ Abstract concepts, symbolic reasoning → Common LISP
│   Examples: Compilers, AI, symbolic math, protocol design
│
├─ Simple, portable utility → BASIC
│   Examples: Data conversion, quick calculations, simple tools
│
├─ Policy, rules, logical inference → Prolog
│   Examples: Compliance checking, constraint solving, expert systems
│
├─ System orchestration, DSL → TCL
│   Examples: Infrastructure automation, CI/CD, glue code
│
└─ Distributed systems, fault tolerance → Erlang/Elixir
    Examples: Microservices, real-time systems, high availability
```

**Secondary considerations:**

- **Performance critical?** Consider adding Rust or C interfacing with primary language
- **Team expertise?** Factor in learning curve vs long-term maintainability
- **Existing ecosystem?** Leverage libraries but don't let them dictate architecture
- **Portability?** BASIC for maximum portability, Erlang/Elixir for distributed portability

## Development Practices

### Literate Programming

Our coding style is derived from **Donald Knuth's Literate Programming**.

**Core principle:** Programs are written for humans to read, with machine-executable code as a byproduct.

**In practice:**

- Code is embedded in comprehensive documentation
- Explanation comes first, code follows
- Documentation and code are maintained as a single artifact
- Use tools like noweb, org-babel, or language-specific literate tools

**Example structure:**

```lisp
# Understanding Service Discovery

Service discovery allows containers to find each other by name rather than
hardcoded IP addresses. This is critical in dynamic environments where
containers may be rescheduled to different hosts.

## The Discovery Process

When a service starts, it must:
1. Register itself with the discovery service
2. Announce its capabilities
3. Monitor for changes to dependencies

<<register-service>>=
(defun register-service (name address port metadata)
  "Register a service with the discovery backend.

  NAME is the logical service name (e.g., 'api-server')
  ADDRESS is the IP address where the service is reachable
  PORT is the TCP port the service listens on
  METADATA is an alist of additional service properties"
  (let ((record (make-service-record name address port metadata)))
    (store-in-dns record)
    (broadcast-update record)))
@

The service record must conform to our standard schema...
```

### Domain Driven Design (DDD)

**Focus on the domain and domain logic:**

- Ubiquitous language: Use domain terms in code, not technical jargon
- Bounded contexts: Clear boundaries between different parts of the system
- Entities and value objects: Model domain concepts directly
- Aggregates: Consistency boundaries that match domain rules

**Example:**

```lisp
;; Bad: Technical jargon
(defclass data-holder () ...)
(defun process-data (data) ...)

;; Good: Domain language
(defclass service-registration () ...)
(defun register-with-discovery (service) ...)
```

### Behavior Driven Development (BDD)

**Specify behavior in domain terms:**

- Given-When-Then scenarios
- Executable specifications
- Collaboration between domain experts and developers

**Example:**

```gherkin
Scenario: Registering a new service
  Given CoreDNS is running
  And no service named "api-server" exists
  When we register "api-server" at 10.88.0.10:8080
  Then a DNS A record should exist for "api-server.services.local"
  And the record should point to 10.88.0.10
  And the service should respond to health checks
```

### Test Driven Development (TDD)

**Write tests before implementation:**

- Red: Write failing test of the minimal function that satisfies the requirement
- Green: Make it pass with minimal code
- Refactor: Improve code while keeping tests green by adding functionality to tests and then writing code to pass them

**Why:** Tests document expected behavior, enable refactoring, prevent regressions

## Reuse and Composition

We reuse and compose at every opportunity.

### Software Object Database

We maintain a comprehensive database of every software object (function, class, procedure, schema, protocol, behavior, etc.) that tracks:

1. **Abstract syntax**: The general objective or purpose of the object
2. **Authorial provenance**: Who created this implementation, when, why
3. **Version**: Using a scheme with flexibility and long-term robustness of NATO Stock Number

**Compatible with:**

- NATO Stock Number scheme (hierarchical classification)
- Wikifunctions Catalogue classification (semantic categorization)

**Search capabilities:**

- By name: `find-function "parse-config"`
- By abstract syntax: `find-by-purpose "parse configuration files"`
- By stock number: `find-by-nsn "7025-01-234-5678"`
- By part number: `find-by-part "CFG-PARSER-001"`
- By catalogue classification: `find-by-category "parsers/configuration"`
- By author: `find-by-author "jsmith"`
- By provenance: `find-by-provenance "refactored from legacy system X"`

**Example object metadata:**

```text
Name: parse-yaml-config
Abstract Syntax: (parse (config yaml) -> data-structure)
Purpose: Parse YAML configuration files into internal data structures
Stock Number: 7025-01-CFG-YAML-001
Part Number: CFG-PARSER-YAML-v2
Catalogue: parsers/configuration/yaml
Author: jsmith
Provenance: Derived from original XML parser, adapted for YAML
Version: 2.3.1
License: AGPLv3
Dependencies: [yaml-lib-v1.2, error-handling-v3.1]
Test Coverage: 98%
Safety Level: NASA-Power-of-10 compliant
```

**Benefits:**

- **Discoverability**: Find existing solutions before writing new code
- **Provenance tracking**: Understand where code came from and why
- **Impact analysis**: Know what depends on what
- **Compliance**: Track license compatibility, safety certifications
- **Reuse metrics**: Measure actual reuse across projects

## Licensing and Tracking

### Default License

All of our software is licensed **AGPLv3** by default unless restricted to a lesser license.

**Why AGPLv3:**

- Copyleft: Improvements must be shared
- Network provision: SaaS usage triggers share-alike
- Patent protection: Explicit patent grant and retaliation
- Compatible with continuous improvement philosophy

**Exceptions:**

- Libraries intended for wide adoption: LGPL or MIT
- Integration with proprietary systems: Compatible license required
- Customer requirements: Document deviation in SBOM

### Software Bill of Materials (SBOM)

We track programs, components, and individual software objects using **SPDX standard software bill of materials**.

**What we track:**

- Every component and its license
- Dependencies and their versions
- Cryptographic hashes for integrity
- Security vulnerabilities (CVEs)
- Authorship and provenance
- Export control classification (if applicable)

**Example SBOM entry:**

```json
{
  "spdxVersion": "SPDX-2.3",
  "name": "service-discovery-agent",
  "packages": [
    {
      "name": "yaml-config-parser",
      "versionInfo": "2.3.1",
      "licenseConcluded": "AGPL-3.0-or-later",
      "filesAnalyzed": true,
      "supplier": "Organization: Internal",
      "originator": "Person: jsmith",
      "checksums": [{
        "algorithm": "SHA256",
        "checksumValue": "abc123..."
      }]
    }
  ],
  "relationships": [
    {
      "spdxElementId": "service-discovery-agent",
      "relationshipType": "DEPENDS_ON",
      "relatedSpdxElement": "yaml-config-parser"
    }
  ]
}
```

## Coding Standards

### NASA's Power of 10

Our coding standards are derived from **NASA's "The Power of 10: Rules for Developing Safety-Critical Code"** as we assume that any of our code could, at any time and without our consultation, become part of a safety-critical system.

**The Core Principle:**

Code is everywhere. Build it assuming lives are on the line.

**The 10 Rules:**  (interpret both the letter of the rules and the spirit when the literal rule is impractical or impossible)

1. **Restrict to simple control flow**: Unbounded execution time kills people
   - *In C*: No goto, setjmp, longjmp, recursion
   - *In LISP/Prolog/Elixir*: Recursion must provably terminate with bounded resources
   - *Spirit*: Every code path must have predictable execution time and resource usage

2. **Give all loops a fixed upper bound**: Provable termination
   - All iteration must have a hard limit
   - Never depend on untrusted input for bounds
   - Document why loops terminate

3. **Don't use dynamic memory allocation after initialization**: Predictable memory usage
   - No unbounded memory growth
   - Pre-allocate or use fixed-size structures
   - Know maximum memory footprint at design time

4. **Functions should be short**: Max 60 lines, single purpose
   - One function, one purpose
   - If you can't see it all on screen, it's too long
   - Easier to verify, test, and understand

5. **Use minimum two assertions per function**: Check preconditions and postconditions
   - Assert assumptions at entry
   - Assert guarantees at exit
   - Make contracts explicit

6. **Declare data at smallest possible scope**: Minimize state visibility
   - Data should live where it's used
   - Limit lifetime and visibility
   - Reduce coupling

7. **Check return values**: Never ignore error codes
   - Every fallible operation must be checked
   - Errors must be handled or propagated
   - Silent failures kill people

8. **Limit preprocessor use**: No macro magic, inline code only
   - Code should be readable as written
   - No hidden control flow
   - What you see is what executes

9. **Limit pointer use**: One level of dereferencing
   - Complexity grows exponentially with indirection
   - `*p` is manageable, `**p` is dangerous, `***p` is insane
   - Use clear data structures instead

10. **Compile with all warnings enabled**: Treat warnings as errors
    - The compiler knows things you don't
    - Warnings are bugs waiting to happen
    - Zero tolerance

**Recursion Clarification:**

Rule 1's ban on recursion is about **unbounded execution time**, not recursion itself.

**Acceptable recursion:**

- Structural recursion on provably finite data
- Tail recursion with compiler optimization verified
- Bounded recursion with explicit depth limits
- All cases require termination proof (informal acceptable)

**Unacceptable recursion:**

- Unbounded recursion on untrusted input
- No termination proof
- Cyclic data structures without guards
- Unknown maximum depth

**Examples:**

```lisp
;; GOOD: Structural recursion, provably terminates
(defun sum-list (nums)
  "Termination: Recursion on strictly smaller input (list tail).
   Base case: Empty list.
   Measure: Length of nums."
  (if (null nums)
      0
      (+ (car nums) (sum-list (cdr nums)))))

;; BAD: Unbounded recursion on untrusted input
(defun fetch-chain (url)
  "NO TERMINATION PROOF: Could recurse forever!"
  (let ((data (http-get url)))
    (when-let ((next (parse-next-url data)))
      (fetch-chain next))))  ; Depth depends on untrusted data

;; GOOD: Bounded recursion with depth limit
(defun fetch-chain (url &optional (depth 0))
  "Termination: Hard limit at MAX-CHAIN-DEPTH.
   Base case: depth >= limit or no next URL.
   Measure: MAX-CHAIN-DEPTH - depth."
  (when (< depth MAX-CHAIN-DEPTH)
    (let ((data (http-get url)))
      (when-let ((next (parse-next-url data)))
        (fetch-chain next (1+ depth))))))
```

**Termination Proof Template:**

For every recursive function, document:

1. **Base case**: When does recursion stop?
2. **Recursive case**: Why are we closer to the base case?
3. **Measure**: What decreases on each call? (List length, number, depth counter)
4. **Bound**: What's the maximum depth/time?

### Core Prohibitions of Computational Systems

Additionally, we conform to **"The Core Prohibitions of Computational Systems"** put forth by thecultofian.com as the minimal ethical standard for autonomous systems, as we assume that any of our code could, at any time and without our consultation, become part of an autonomous system.

**The prohibitions** (paraphrased):

1. **No lethal autonomous weapons**: Code must not make life-or-death decisions without human oversight
2. **No mass surveillance**: Systems must not enable dragnet monitoring of populations
3. **No social credit systems**: Automated judgment of human worth is prohibited
4. **No manipulation**: Systems must not exploit cognitive biases to manipulate behavior
5. **No discrimination amplification**: Algorithms must not encode or amplify bias
6. **No opacity**: Decisions affecting humans must be explainable
7. **No lock-in**: Users must be able to leave and take their data
8. **No planned obsolescence**: Systems must be maintainable and upgradeable

**In practice:**

- Log all automated decisions with reasoning
- Provide human override mechanisms
- Make algorithms auditable
- Design for interoperability and data portability
- Document assumptions and limitations
- Test for bias and fairness
- Enable user control and transparency

## Software Quality

We build quality products by rigorously **eliminating waste** from our process, our environment, our systems, and our models.

### Waste Elimination

**Categories of waste:**

1. **Process waste**:
   - Unnecessary meetings → Use async communication
   - Manual repetitive tasks → Automate with scripts
   - Context switching → Batch similar work
   - Waiting for approvals → Trust and verify

2. **Environment waste**:
   - Inconsistent tooling → Standardize on Podman, CoreDNS, Caddy, etc.
   - Manual configuration → Infrastructure as code
   - Snowflake servers → Immutable infrastructure
   - Unclear documentation → Literate programming

3. **System waste**:
   - Unused features → YAGNI (You Aren't Gonna Need It)
   - Premature optimization → Measure first
   - Technical debt → Continuous refactoring
   - Duplicate code → Reuse and compose

4. **Model waste**:
   - Wrong abstractions → Domain-driven design
   - Leaky abstractions → Clear boundaries
   - Over-engineering → Simplest thing that works
   - Under-modeling → Capture domain knowledge

**Continuous improvement cycle:**

```text
Identify waste → Measure impact → Eliminate → Verify → Repeat
```

## Integration with Infrastructure Preferences

This commander's intent informs our infrastructure tool choices documented in `tool-preferences.md`:

- **Podman over Docker**: Aligns with waste elimination (no daemon overhead) and safety (rootless)
- **CoreDNS**: Policy-driven DNS (natural fit for Prolog-based policy enforcement)
- **Caddy**: Simple configuration (literate config files), automatic HTTPS (safety by default)
- **wireguard**: Minimal attack surface, auditable code (NASA Power of 10 philosophy)
- **eBPF**: Kernel-level safety, can't crash kernel (safety-critical standards)

All infrastructure decisions flow from these core principles.

## Quick Reference

**Language selection:**

- Abstract concepts → Common LISP
- Simple utilities → BASIC
- Policy & logic → Prolog
- System glue & DSLs → TCL
- Distributed systems → Erlang/Elixir

**Development practices:**

- Literate Programming (Knuth)
- Domain Driven Design
- Behavior Driven Development
- Test Driven Development

**Quality standards:**

- NASA Power of 10 (safety-critical)
- Core Prohibitions (ethical autonomous systems)
- SPDX SBOM (component tracking)
- AGPLv3 (default license)

**Philosophy:**

- Outcome-oriented
- Continuous improvement
- Mission-type orders
- Eliminate waste

---

This document captures the commander's intent: the "why" behind our technical decisions. All other documentation (tool preferences, practices, workflows) should align with these principles.
