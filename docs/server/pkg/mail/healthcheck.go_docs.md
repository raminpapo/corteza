# healthcheck.go

## File Metadata
- **Path**: `server/pkg/mail/healthcheck.go`
- **Size**: 273 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package mail

import (
	"context"
	"fmt"
)

// Healtcheck for (global) scheduler
func Healthcheck(ctx context.Context) error {
	if defaultDialerError == nil {
		return defaultDialerError
	}

	if defaultDialer == nil {
		return fmt.Errorf("uninitialized")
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

