# go_above_19.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/go_above_19.go`
- **Size**: 378 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
//+build go1.9

package reflect2

import (
	"unsafe"
)

//go:linkname resolveTypeOff reflect.resolveTypeOff
func resolveTypeOff(rtype unsafe.Pointer, off int32) unsafe.Pointer

//go:linkname makemap reflect.makemap
func makemap(rtype unsafe.Pointer, cap int) (m unsafe.Pointer)

func makeMapWithSize(rtype unsafe.Pointer, cap int) unsafe.Pointer {
	return makemap(rtype, cap)
}

```



## Overview

+build go1.9

This file contains 17 lines of go code.

## Detailed Analysis

**Types**: unsafe, unsafe, unsafe

**Functions**: resolveTypeOff, makemap, makeMapWithSize

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

