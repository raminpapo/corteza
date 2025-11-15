# go_below_118.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/go_below_118.go`
- **Size**: 531 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
//+build !go1.18

package reflect2

import (
	"unsafe"
)

// m escapes into the return value, but the caller of mapiterinit
// doesn't let the return value escape.
//go:noescape
//go:linkname mapiterinit reflect.mapiterinit
func mapiterinit(rtype unsafe.Pointer, m unsafe.Pointer) (val *hiter)

func (type2 *UnsafeMapType) UnsafeIterate(obj unsafe.Pointer) MapIterator {
	return &UnsafeMapIterator{
		hiter:      mapiterinit(type2.rtype, *(*unsafe.Pointer)(obj)),
		pKeyRType:  type2.pKeyRType,
		pElemRType: type2.pElemRType,
	}
}
```



## Overview

+build !go1.18

This file contains 21 lines of go code.

## Detailed Analysis

**Types**: unsafe

**Functions**: mapiterinit, UnsafeIterate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

