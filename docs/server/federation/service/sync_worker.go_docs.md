# sync_worker.go

## File Metadata
- **Path**: `server/federation/service/sync_worker.go`
- **Size**: 270 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package service

import (
	"context"
	"time"
)

type (
	worker interface {
		PrepareForNodes(ctx context.Context, sync *Sync, urls chan Url)
		Watch(ctx context.Context, delay time.Duration, limit int)
	}
)

const (
	defaultDelay = time.Second * 10
	defaultPage  = 10
)

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

