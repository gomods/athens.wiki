Written by:

- [Aaron Schlesinger](https://github.com/arschles)
- [Michal Pristas](https://github.com/michalpristas)
- [Brian Ketelsen](https://github.com/bketelsen)

**Olympus** is a Go package registry service that is hosted globally across multiple cloud providers. The **global deployment** will have a DNS name (i.e. `olympus.golang.org`) that round-robins across each **cloud deployment**. We will use the following **cloud deployments** for _example only_ in this document:

- Microsoft Azure (hosted at `microsoft.olympus.golang.org`)
- Google Cloud (hosted at `google.olympus.golang.org`)
- Amazon AWS (hosted at `amazon.olympus.golang.org`)

Regardless of which **cloud deployment** is routed to, the **global deployment** must provide up-to-date (precise definition below) module metadata & code.

We intend to create a foundation (the TBD foundation) that manages **global deployment** logistics and governs how each **cloud deployment** participates.

# Glossary

In this document, we will use the following keywords and symbols:

- `OA` - the Olympus **cloud deployment** hosted on Amazon AWS
- `OG` - the Olympus **cloud deployment** hosted on Google Cloud
- `OM` - the Olympus **cloud deployment** hosted on Microsoft Azure
- `MxVy` - the module `x` at version `y`

# Properties of Olympus

Olympus should obey the following invariants:

- No existing module or version should ever be deleted or modified
    - Except for exceptional cases, like a DMCA takedown (more below)
- Module metadata & code may be eventually consistent across **cloud deployments**

These properties are both important to design the **global deployment** and to ensure repeatable builds in the Go community as much as is possible.

# Technical Challenges

An Olympus **cloud deployment** has two major concerns:

- Sharing module metadata & code
- Staying current with what other Olympus **cloud deployments** are available

For the rest of this document, we’ll refer to these concerns as **data exchange** and **membership**, respectively.

Olympus will use separate protocols to do **data exchange** and **membership**.

# Data Exchange

The overall design of the **global deployment** should ensure the following:

- Module metadata and code is fetched from the appropriate source (i.e. a VCS)
- Module metadata and code is replicated across all **cloud deployments**. As previously stated, replication may be eventually consistent.

Each **cloud deployment** holds a module database and an event log. The module database holds metadata and code for all modules that the cloud deployment is aware of, and the event log records all the operations the cloud deployment has done in its lifetime.

# The Module Database

The module database is an up-to-date, rendered version of the event log. It is used to serve the vgo download API. For example, if the event log holds:

```console
ADD MxV1
```

Then the database will hold metadata about `MxV1` and its code (likely stored in a CDN).

Then, when vgo makes a request to the **global deployment**, that request is routed to an individual **cloud deployment** (using round robin DNS as stated above). If that **cloud deployment** has the requested module in its database, it returns a response compatible with the vgo download protocol.

## Cache Misses

If an individual **cloud deployment** gets a request for a module that is not in its database, it returns a "not found" (i.e. HTTP 404) response to vgo and begins a cache fill operation in the background. This background operation is detailed in the "pull synchronization" section below.

# The Event Log

Each **cloud deployment** holds an append-only event log. The log holds every module operation that it and other **cloud deployments** have done. Operations include:

- Downloading code & metadata from a source (i.e. a VCS)
- Module deletions (DMCA takedown, security vulnerability, or other edge case)
- Module deprecations
- Cloud version increments (see below)
- Replicating code & metadata from other **cloud deployment**s (see below)

## Event Log Replication

**Cloud deployment**s will replicate event logs proactively and reactively. We call proactive replication "push synchronizatio" and reactive replication "pull synchronization" in this document.

### Pull Syncronization

To achieve consistency between different Olympus **cloud deployment**s, each runs a background job to keep up to date with its peers. This job is executed in two cases:

- Every timer tick `T`
- After a cache miss

Each **cloud deployment** holds a log version number called `last_replicated` for each other **cloud deployment**'s log. The **cloud deployment** that is doing the pull will request all events in the target **cloud deployment** after `last_replicated`.

---


As an Olympus deployment receives event log updates from another deployment, it merges those logs into its own pending copy, applying database changes and deduplicating entries as it merges. Then, the deployment can process new entries:
Downloading module bits, 
Storing it in backing store,
Preparing CDN links,
Moving the pending log entry to the working log
Example 1:
T0 - OM has MxV1
T1 - force tag to MxV1a
T2 - cache-miss on OA
T3 - pull on each

OM - pulls OA[-], OG [] => [MxV1]
OA - pulls OM[MxV1], OG[] => [MxV1 | MxV1a] --dedup-> [MxV1]
OG - pulls OM[MxV1], OA[] => [MxV1]
Example 2:
T0 - OM has MxV1
T1 - force tag to MxV1a
T2 - cache-miss on OA
T3 - force tag to MxV1b
T4 - cache miss on OG
T5 - pull on each

OM - pulls OA[-], OG [] => [MxV1]
OA - pulls OM[MxV1], OG[] => [MxV1 | MxV1a] --dedup-> [MxV1]
// OG variation where OA is already synced
OG - pulls OM[MxV1], OA[MxV1] => [MxV1 | MxV1 | MxV1b] --dedup-> [MxV1]
-- or -- // OA is not synced yet
OG - pulls OM[MxV1], OA[] => [MxV1 | MxV1b] --dedup-> [MxV1]
