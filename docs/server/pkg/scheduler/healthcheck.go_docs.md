# healthcheck.go

## File Metadata
- **Path**: `server/pkg/scheduler/healthcheck.go`
- **Size**: 255 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package scheduler

import (
	"context"
	"fmt"
)

// Healtcheck for (global) scheduler
func Healthcheck(ctx context.Context) error {
	if gScheduler == nil {
		return nil
	}

	if gScheduler.ticker() == nil {
		return fmt.Errorf("stopped")
	}

	return nil
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: Healthcheck

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

