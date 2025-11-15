# xxhash_safe.go

## File Metadata
- **Path**: `server/vendor/github.com/cespare/xxhash/v2/xxhash_safe.go`
- **Size**: 413 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
//go:build appengine
// +build appengine

// This file contains the safe implementations of otherwise unsafe-using code.

package xxhash

// Sum64String computes the 64-bit xxHash digest of s.
func Sum64String(s string) uint64 {
	return Sum64([]byte(s))
}

// WriteString adds more data to d. It always returns len(s), nil.
func (d *Digest) WriteString(s string) (n int, err error) {
	return d.Write([]byte(s))
}

```



## Overview

go:build appengine
+build appengine
This file contains the safe implementations of otherwise unsafe-using code.
Sum64String computes the 64-bit xxHash digest of s.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: Sum64String, WriteString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

