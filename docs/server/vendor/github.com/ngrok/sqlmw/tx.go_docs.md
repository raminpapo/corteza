# tx.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/tx.go`
- **Size**: 437 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package sqlmw

import (
	"context"
	"database/sql/driver"
)

type wrappedTx struct {
	intr   Interceptor
	ctx    context.Context
	parent driver.Tx
}

// Compile time validation that our types implement the expected interfaces
var (
	_ driver.Tx = wrappedTx{}
)

func (t wrappedTx) Commit() (err error) {
	return t.intr.TxCommit(t.ctx, t.parent)
}

func (t wrappedTx) Rollback() (err error) {
	return t.intr.TxRollback(t.ctx, t.parent)
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: wrappedTx

**Functions**: Commit, Rollback

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

