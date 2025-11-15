# unsafe_ptr.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/unsafe_ptr.go`
- **Size**: 1,035 bytes
- **Language**: go
- **Lines**: 46

## Source Code

```go
package reflect2

import (
	"reflect"
	"unsafe"
)

type UnsafePtrType struct {
	unsafeType
}

func newUnsafePtrType(cfg *frozenConfig, type1 reflect.Type) *UnsafePtrType {
	return &UnsafePtrType{
		unsafeType: *newUnsafeType(cfg, type1),
	}
}

func (type2 *UnsafePtrType) IsNil(obj interface{}) bool {
	if obj == nil {
		return true
	}
	objEFace := unpackEFace(obj)
	assertType("Type.IsNil argument 1", type2.ptrRType, objEFace.rtype)
	return type2.UnsafeIsNil(objEFace.data)
}

func (type2 *UnsafePtrType) UnsafeIsNil(ptr unsafe.Pointer) bool {
	if ptr == nil {
		return true
	}
	return *(*unsafe.Pointer)(ptr) == nil
}

func (type2 *UnsafePtrType) LikePtr() bool {
	return true
}

func (type2 *UnsafePtrType) Indirect(obj interface{}) interface{} {
	objEFace := unpackEFace(obj)
	assertType("Type.Indirect argument 1", type2.ptrRType, objEFace.rtype)
	return type2.UnsafeIndirect(objEFace.data)
}

func (type2 *UnsafePtrType) UnsafeIndirect(ptr unsafe.Pointer) interface{} {
	return packEFace(type2.rtype, *(*unsafe.Pointer)(ptr))
}

```



## Overview

This is a go file.

This file contains 46 lines of go code.

## Detailed Analysis

**Types**: UnsafePtrType

**Functions**: newUnsafePtrType, IsNil, UnsafeIsNil, LikePtr, Indirect, UnsafeIndirect

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

