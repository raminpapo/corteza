# tx.go

## File Metadata
- **Path**: `server/store/tx.go`
- **Size**: 149 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
package store

import (
	"context"
)

func Tx(ctx context.Context, s Storer, fn func(context.Context, Storer) error) error {
	return s.Tx(ctx, fn)
}

```



## Overview

This is a go file.

This file contains 9 lines of go code.

## Detailed Analysis

**Functions**: Tx

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

