# sha256blockSha_amd64.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/sha256-simd/sha256blockSha_amd64.go`
- **Size**: 103 bytes
- **Language**: go
- **Lines**: 6

## Source Code

```go
//+build !noasm,!appengine

package sha256

//go:noescape
func blockSha(h *[8]uint32, message []uint8)

```



## Overview

+build !noasm,!appengine
go:noescape

This file contains 6 lines of go code.

## Detailed Analysis

**Functions**: blockSha

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

