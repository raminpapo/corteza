# README.adoc

## File Metadata
- **Path**: `server/store/adapters/rdbms/instrumentation/README.adoc`
- **Size**: 877 bytes
- **Language**: text
- **Lines**: 23

## Source Code

```text
= RDBMS Store instrumentation & debug

This package provides wrap around `database/sql/driver` that logs and measures db activities that pass through store.

== Current capabilities

=== Debug wrapper

Logging of all activities (connections, queries, execs, transactions) and activity duration measures.
This feature should be used in development env and disabled in production.

.To enable debugging, use extra * parameter for DSN:
====
DB_DSN="postgres+debug://crust:crust@localhost:5432/crust?sslmode=disable&"
====

In previous versions similar functionality was enabled by setting `DB_LOGGER` environmental variable.
This is no longer supported because of migration to "store" architecture and ability to selectively enable this
only for specific connections.

== Plans

This package will support proper instrumentation, tracing and metrics via OpenTracing/OpenTelemetry.

```



## Overview

This is a text file.

This file contains 23 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

