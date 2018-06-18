The go package repository system has two components, the central repository ([Olympus](https://github.com/gomods/athens/wiki/The-Central-Package-Registry-(Olympus))), and proxies (Zeus). This document details the role and function of Zeus.

# The Role of the Zeus

We intend Zeus proxies to be deployed primarily inside of enterprises to:

- Host private modules
- Exclude access to public modules
- Cache public modules

Importantly, the Zeus proxy is not intended to be a complete _mirror_ of an upstream registry. For public modules, its role is to cache and provide access control.

# Zeus Details

First and foremost, a Zeus server exposes the same vgo download protocol as Olympus. Since it doesn't have the multi-cloud requirements as Olympus does, it supports simpler backend data storage mechanisms. We plan to release a proxy with several backends including:

- In-memory
- Disk
- RDBMS
- Cloud blob storage

Users who want to target a Zeus proxy configure their `vgo` CLI to point to the proxy, and then execute commands as normal.

# Cache Misses

When a user requests a module `MxV1` from a Zeus proxy and the proxy doesn't have `MxV1` in its cache, it first determines whether `MxV1` is private or not private.

If it's private, it immediately does a cache fill operation from the internal VCS.

If it's not private, Zeus consults its exclude list for non-private modules (see below). If `MxV1` is on the exclude list, Zeus returns 404 and does nothing else. If `MxV1` is not on the exclude list, Zeus executes the following algorithm:

```
olympusDetails := lookupOnOlympus(MxV1)
if olympusDetails == nil {
	return 404 // if olympus doesn't have the thing, just bail out
}
return olympusDetails.baseURL
```

The important part of this algorithm is `lookupOnOlympus`. That function queries an endpoint on Olympus that either:

- Returns 404 if it has `MxV1` in the registry
- Returns the base URL for MxV1 if it has `MxV1` in the registry

Finally, if `MxV1` is fetched from an Olympus server, a background job will be created to periodically check `MxV1` for deletions and/or deprecations. In the event that one happens, Zeus will delete it from the cache.

_In a later version of the project, we may implement an event stream on Olympus that Zeus can subscribe to and listen for deletions/deprecations on modules that it cares about_

# Exclude Lists and Private Module Filters

To accommodate private (i.e. enterprise) deployments, Zeus maintains two important access control mechanisms:

- Private module filters
- Exclude lists for public modules

## Private Module Filters

Private module filters are string globs that tell Zeus what is a private module. For example, the string `github.internal.com/**` tells Zeus:

- To never make requests to the public internet (i.e. to Olympus) regarding this module
- To download module code (in its cache filling mechanism) from the VCS at `github.internal.com`

## Exclude Lists for Public Modules

Exclude lists for public modules are also globs that tell Zeus what modules it should never download from Olympus. For example, the string `github.com/arschles/**` tells Zeus to always return `404 Not Found` to clients.