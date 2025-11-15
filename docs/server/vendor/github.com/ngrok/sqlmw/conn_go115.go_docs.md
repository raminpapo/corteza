# conn_go115.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/conn_go115.go`
- **Size**: 300 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
// +build go1.15

package sqlmw

import (
	"database/sql/driver"
)

var _ driver.SessionResetter = wrappedConn{}

func (c wrappedConn) IsValid() bool {
	conn, ok := c.parent.(driver.Validator)
	if !ok {
		// the default if driver.Validator is not supported
		return true
	}

	return conn.IsValid()
}

```



## Overview

+build go1.15

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: IsValid

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

