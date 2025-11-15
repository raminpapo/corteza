# unsafe_iface.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/unsafe_iface.go`
- **Size**: 1,291 bytes
- **Language**: go
- **Lines**: 64

## Source Code

```go
package reflect2

import (
	"reflect"
	"unsafe"
)

type iface struct {
	itab *itab
	data unsafe.Pointer
}

type itab struct {
	ignore unsafe.Pointer
	rtype  unsafe.Pointer
}

func IFaceToEFace(ptr unsafe.Pointer) interface{} {
	iface := (*iface)(ptr)
	if iface.itab == nil {
		return nil
	}
	return packEFace(iface.itab.rtype, iface.data)
}

type UnsafeIFaceType struct {
	unsafeType
}

func newUnsafeIFaceType(cfg *frozenConfig, type1 reflect.Type) *UnsafeIFaceType {
	return &UnsafeIFaceType{
		unsafeType: *newUnsafeType(cfg, type1),
	}
}

func (type2 *UnsafeIFaceType) Indirect(obj interface{}) interface{} {
	objEFace := unpackEFace(obj)
	assertType("Type.Indirect argument 1", type2.ptrRType, objEFace.rtype)
	return type2.UnsafeIndirect(objEFace.data)
}

func (type2 *UnsafeIFaceType) UnsafeIndirect(ptr unsafe.Pointer) interface{} {
	return IFaceToEFace(ptr)
}

func (type2 *UnsafeIFaceType) IsNil(obj interface{}) bool {
	if obj == nil {
		return true
	}
	objEFace := unpackEFace(obj)
	assertType("Type.IsNil argument 1", type2.ptrRType, objEFace.rtype)
	return type2.UnsafeIsNil(objEFace.data)
}

func (type2 *UnsafeIFaceType) UnsafeIsNil(ptr unsafe.Pointer) bool {
	if ptr == nil {
		return true
	}
	iface := (*iface)(ptr)
	if iface.itab == nil {
		return true
	}
	return false
}

```



## Overview

This is a go file.

This file contains 64 lines of go code.

## Detailed Analysis

**Types**: iface, itab, unsafe, UnsafeIFaceType

**Functions**: IFaceToEFace, newUnsafeIFaceType, Indirect, UnsafeIndirect, IsNil, UnsafeIsNil

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

