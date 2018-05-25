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

Each **cloud deployment** holds a log version number called `last_replicated` for each other **cloud deployment**'s log. For this example, we will use `OM` as the **cloud deployment** that is pulling events, and `OA` as the target to pull from.

`OM` will request events from `OA` after `last_replicated(OA)`. As `OM` receives log entries from `OA`, it merges each log entry into its working event log. If the event log already contains a log entry it receives, `OM` ignores the incoming one. Otherwise, `OM` downloads module metadata and source code (the zip file) from `OA` to own backing storage.

It's important to note that _all operations on `OM`'s event log must be serialized_. The same goes for all **cloud deployment**'s event logs. This property enables `OM` to pull from multiple **cloud deployment**s concurrently.

After `OM` processes all log entries from `OA`, it updates its `last_replicated(OA)` pointer to the last entry it received from `OA`.

### Push Synchronization

We introduce push synchronization as an optimization to proactively keep logs in sync across clouds. We'll use `OM` and `OA` as examples again in this section.

When `OA` downloads a new module from an appropriate source that is not a **cloud deployment** (i.e. a VCS), it will do the following:

1. Create a new log entry
1. Download the metadata and source code to its storage (likely a CDN)
1. Attempt to push the new log entry to `OA`

If `OM` fails to push the new log entry to `OA`, it does not retry and proceeds. Missed pushes will be handled by pull synchronization.

If `OM` succeeds, `OA` will receive the log entry. `OA` will _not_ update its `last_replicated(OM)` pointer, howver.it succeeds, `OA` will receive the log entry, append it as appropriate, and download code/metadata from `OM`. It will not, however, update its `last_replicated(OM)` pointer. Future pull synchronization will receive that log entry and simply deduplicate. We do this to avoid dropping log entries in the event of future push failures before the next pull synchronization.

In practice, this means that the actual processing work on the next pull synchronization is equal to `latest_changes - received_push_notifications`.
