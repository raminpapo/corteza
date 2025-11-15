# conn_str_go118.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/msdsn/conn_str_go118.go`
- **Size**: 344 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
// +build go1.18

package msdsn

// disableRetryDefault is false for Go versions 1.18 and higher. This matches
// the behavior requested in issue #586. A query that fails at the start due to
// a bad connection is automatically retried. An error is returned only if the
// query fails all of its retries.
const disableRetryDefault bool = false

```



## Overview

+build go1.18
disableRetryDefault is false for Go versions 1.18 and higher. This matches
the behavior requested in issue #586. A query that fails at the start due to
a bad connection is automatically retried. An error is returned only if the
query fails all of its retries.

This file contains 9 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

