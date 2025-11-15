# context.go

## File Metadata
- **Path**: `server/vendor/github.com/jonboulle/clockwork/context.go`
- **Size**: 790 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package clockwork

import (
	"context"
)

// contextKey is private to this package so we can ensure uniqueness here. This
// type identifies context values provided by this package.
type contextKey string

// keyClock provides a clock for injecting during tests. If absent, a real clock should be used.
var keyClock = contextKey("clock") // clockwork.Clock

// AddToContext creates a derived context that references the specified clock.
func AddToContext(ctx context.Context, clock Clock) context.Context {
	return context.WithValue(ctx, keyClock, clock)
}

// FromContext extracts a clock from the context. If not present, a real clock is returned.
func FromContext(ctx context.Context) Clock {
	if clock, ok := ctx.Value(keyClock).(Clock); ok {
		return clock
	}
	return NewRealClock()
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: identifies, contextKey

**Functions**: AddToContext, FromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

