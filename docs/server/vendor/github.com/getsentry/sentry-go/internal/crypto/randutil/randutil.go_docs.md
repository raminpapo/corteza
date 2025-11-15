# randutil.go

## File Metadata
- **Path**: `server/vendor/github.com/getsentry/sentry-go/internal/crypto/randutil/randutil.go`
- **Size**: 459 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package randutil

import (
	"crypto/rand"
	"encoding/binary"
)

const (
	floatMax  = 1 << 53
	floatMask = floatMax - 1
)

// Float64 returns a cryptographically secure random number in [0.0, 1.0).
func Float64() float64 {
	// The implementation is, in essence:
	//	return float64(rand.Int63n(1<<53)) / (1<<53)
	b := make([]byte, 8)
	_, err := rand.Read(b)
	if err != nil {
		panic(err)
	}
	return float64(binary.LittleEndian.Uint64(b)&floatMask) / floatMax
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Float64

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

