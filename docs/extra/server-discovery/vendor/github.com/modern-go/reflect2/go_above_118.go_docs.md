# go_above_118.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/go_above_118.go`
- **Size**: 552 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
//+build go1.18

package reflect2

import (
	"unsafe"
)

// m escapes into the return value, but the caller of mapiterinit
// doesn't let the return value escape.
//go:noescape
//go:linkname mapiterinit reflect.mapiterinit
func mapiterinit(rtype unsafe.Pointer, m unsafe.Pointer, it *hiter)

func (type2 *UnsafeMapType) UnsafeIterate(obj unsafe.Pointer) MapIterator {
	var it hiter
	mapiterinit(type2.rtype, *(*unsafe.Pointer)(obj), &it)
	return &UnsafeMapIterator{
		hiter:      &it,
		pKeyRType:  type2.pKeyRType,
		pElemRType: type2.pElemRType,
	}
}
```



## Overview

+build go1.18

This file contains 23 lines of go code.

## Detailed Analysis

**Types**: unsafe

**Functions**: mapiterinit, UnsafeIterate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

