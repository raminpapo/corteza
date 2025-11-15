# encoder.go

## File Metadata
- **Path**: `server/pkg/envoy/encoder.go`
- **Size**: 360 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package envoy

import (
	"context"
)

type (
	Provider interface {
		NextInverted(ctx context.Context) (*ResourceState, error)
	}
)

// @todo errors!
func Encode(ctx context.Context, p Provider, e Encoder) error {
	// @todo add support for multiple encoders at the same time.
	// The issue occurs with routines and error handling...
	return e.Encode(ctx, p)
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: Encode

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

