# conn_str_go118pre.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/msdsn/conn_str_go118pre.go`
- **Size**: 337 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
// +build !go1.18

package msdsn

// disableRetryDefault is true for versions of Go less than 1.18. This matches
// the behavior requested in issue #275. A query that fails at the start due to
// a bad connection is not retried. Instead, the detailed error is immediately
// returned to the caller.
const disableRetryDefault bool = true

```



## Overview

+build !go1.18
disableRetryDefault is true for versions of Go less than 1.18. This matches
the behavior requested in issue #275. A query that fails at the start due to
a bad connection is not retried. Instead, the detailed error is immediately
returned to the caller.

This file contains 9 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

