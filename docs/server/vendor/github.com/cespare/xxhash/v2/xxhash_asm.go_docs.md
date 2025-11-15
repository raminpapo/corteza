# xxhash_asm.go

## File Metadata
- **Path**: `server/vendor/github.com/cespare/xxhash/v2/xxhash_asm.go`
- **Size**: 301 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
//go:build (amd64 || arm64) && !appengine && gc && !purego
// +build amd64 arm64
// +build !appengine
// +build gc
// +build !purego

package xxhash

// Sum64 computes the 64-bit xxHash digest of b.
//
//go:noescape
func Sum64(b []byte) uint64

//go:noescape
func writeBlocks(d *Digest, b []byte) int

```



## Overview

go:build (amd64 || arm64) && !appengine && gc && !purego
+build amd64 arm64
+build !appengine
+build gc
+build !purego
Sum64 computes the 64-bit xxHash digest of b.

go:noescape

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: Sum64, writeBlocks

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

