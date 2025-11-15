# upgrade.go

## File Metadata
- **Path**: `server/store/upgrade.go`
- **Size**: 226 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package store

import (
	"context"

	"go.uber.org/zap"
)

// Upgrade runs all needed upgrades on a specific store
func Upgrade(ctx context.Context, log *zap.Logger, s Storer) error {
	s.SetLogger(log)
	return s.Upgrade(ctx)
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: Upgrade

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

