# mssql_go118.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/mssql_go118.go`
- **Size**: 492 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
// +build go1.18

package mssql

// newRetryableError returns an error that allows the database/sql package
// to automatically retry the failed query. Versions of Go 1.18 and higher
// use errors.Is to determine whether or not a failed query can be retried.
// Therefore, we wrap the underlying error in a RetryableError that both
// implements errors.Is for automatic retry and maintains the error details.
func newRetryableError(err error) error {
	return RetryableError{
		err: err,
	}
}

```



## Overview

+build go1.18
newRetryableError returns an error that allows the database/sql package
to automatically retry the failed query. Versions of Go 1.18 and higher
use errors.Is to determine whether or not a failed query can be retried.
Therefore, we wrap the underlying error in a RetryableError that both
implements errors.Is for automatic retry and maintains the error details.

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: newRetryableError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

