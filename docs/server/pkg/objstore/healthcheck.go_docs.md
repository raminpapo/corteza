# healthcheck.go

## File Metadata
- **Path**: `server/pkg/objstore/healthcheck.go`
- **Size**: 176 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
package objstore

import (
	"context"
)

func Healthcheck(s Store) func(ctx context.Context) error {
	return func(ctx context.Context) error {
		return s.Healthcheck(ctx)
	}
}

```



## Overview

This is a go file.

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: Healthcheck

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

