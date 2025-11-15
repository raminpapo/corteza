# result.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/result.go`
- **Size**: 376 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package sqlmw

import (
	"context"
	"database/sql/driver"
)

type wrappedResult struct {
	intr   Interceptor
	ctx    context.Context
	parent driver.Result
}

func (r wrappedResult) LastInsertId() (id int64, err error) {
	return r.intr.ResultLastInsertId(r.parent)
}

func (r wrappedResult) RowsAffected() (num int64, err error) {
	return r.intr.ResultRowsAffected(r.parent)
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Types**: wrappedResult

**Functions**: LastInsertId, RowsAffected

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

