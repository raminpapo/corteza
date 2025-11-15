# conn_go110.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/conn_go110.go`
- **Size**: 295 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
// +build go1.10

package sqlmw

import (
	"context"
	"database/sql/driver"
)

var _ driver.SessionResetter = wrappedConn{}

func (c wrappedConn) ResetSession(ctx context.Context) error {
	conn, ok := c.parent.(driver.SessionResetter)
	if !ok {
		return nil
	}

	return conn.ResetSession(ctx)
}

```



## Overview

+build go1.10

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: ResetSession

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

