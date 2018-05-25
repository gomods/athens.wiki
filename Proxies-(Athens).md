The go package repository system has two components, the central repository ([Olympus](https://github.com/gomods/athens/wiki/The-Central-Package-Registry-(Olympus))), and proxies. This document details the role and function of proxies.

_Note: currently, we refer to proxies as **Athens**. We are aware that this name collides with the repository name, and causes confusion with **Olympus**. We will be working to remediate the name confusion in the future._

## The Role of the Athens

We intend Athens proxies to be deployed primarily inside of enterprises to:

- Host private modules
- Exclude access to public modules

## Athens Details

First and foremost, an Athens server exposes the same vgo download protocol as Olympus. Since it doesn't have the multi-cloud requirements as Olympus does, it supports simpler backend data storage mechanisms. We plan to release a proxy with several backends including:

- In-memory
- Disk
- RDBMS
- Cloud blob storage

### Background Jobs

Athens servers run background jobs similar to those that Olympus runs. On startup, Athens runs a job that calls `olympus.golang.org` to fetch the event log (see [here](https://github.com/gomods/athens/wiki/The-Central-Package-Registry-(Olympus)#the-event-log) for details). 

This request is round-robin'd to a specific Olympus **cloud deployment**, `OM` for this example (see [here](https://github.com/gomods/athens/wiki/The-Central-Package-Registry-(Olympus)#glossary) for nomenclature details).

Athens then fetches the event log from `OM` (`microsoft.olympus.golang.org`), processes each entry and fills its module database with module metadata. Athens operators can choose whether to allow the server to download module source code or point to the `OM`'s database. Athens also stores the following information:

- `microsoft.olympus.golang.org` as its endpoint from which to sync future log entries
- The `last_replicated` pointer for `OM`, which it uses to fetch future log entries

On future fetches, Athens uses the same log merge protocol as described [here](https://github.com/gomods/athens/wiki/The-Central-Package-Registry-(Olympus)#pull-syncronization). Note that Athens will still do background synchronization on cache misses and timer ticks, but Olympus will not do push synchronization.

### Background Sync Failures

We don't plan for outages on any **cloud provider**, but if an Athens server fetches log entries from `microsoft.olympus.golang.org`, and the fetch fails (after a configured number of retries), it:

- Clears its module database
- Clears its `last_replicated` pointer
- Clears its host entry (i.e. what previously was `microsoft.olympus.golang.org`)
- Re-runs its request to `olympus.golang.org`
- Processes the entire event log

### Exclude Lists and Private Packages

To accommodate private (i.e. enterprise) deployments, Athens will include the capability to exclude packages from the global Olympus service. This means that all log entries it receives for a package on the exclude list will be ignored.

Finally, Athens will include an upload API. The purpose of this API is to allow internal deployments to add private modules to the module database. These modules are subject to neither exclude lists (since those lists only apply to the global Olympus deployment) nor the log download rules (especially the failure mode that requires module & log database deletion).