# deadline.go

## File Metadata
- **Path**: `server/vendor/github.com/getsentry/sentry-go/internal/ratelimit/deadline.go`
- **Size**: 619 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package ratelimit

import "time"

// A Deadline is a time instant when a rate limit expires.
type Deadline time.Time

// After reports whether the deadline d is after other.
func (d Deadline) After(other Deadline) bool {
	return time.Time(d).After(time.Time(other))
}

// Equal reports whether d and e represent the same deadline.
func (d Deadline) Equal(e Deadline) bool {
	return time.Time(d).Equal(time.Time(e))
}

// String returns the deadline formatted for debugging.
func (d Deadline) String() string {
	// Like time.Time.String, but without the monotonic clock reading.
	return time.Time(d).Round(0).String()
}

```



## Overview

A Deadline is a time instant when a rate limit expires.

This file contains 22 lines of go code.

## Detailed Analysis

**Types**: Deadline

**Functions**: After, Equal, String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

