# connection_test.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/tests/connection_test.go`
- **Size**: 286 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package tests

import (
	"context"
	"github.com/stretchr/testify/require"
	"testing"
	"time"
)

func TestConnectionPing(t *testing.T) {
	t.Logf("testing %s", conn.dsn)

	toCtx, cfn := context.WithTimeout(ctx, time.Second)
	defer cfn()

	require.NoError(t, conn.db.PingContext(toCtx))
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: TestConnectionPing

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

