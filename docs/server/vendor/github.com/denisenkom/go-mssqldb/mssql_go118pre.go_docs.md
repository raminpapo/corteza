# mssql_go118pre.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/mssql_go118pre.go`
- **Size**: 525 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// +build !go1.18

package mssql

import (
	"database/sql/driver"
)

// newRetryableError returns an error that allows the database/sql package
// to automatically retry the failed query. Versions of Go lower than 1.18
// compare directly to the sentinel error driver.ErrBadConn to determine
// whether or not a failed query can be retried. Therefore, we replace the
// actual error with driver.ErrBadConn, enabling retry but losing the error
// details.
func newRetryableError(err error) error {
	return driver.ErrBadConn
}

```



## Overview

+build !go1.18

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: newRetryableError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

