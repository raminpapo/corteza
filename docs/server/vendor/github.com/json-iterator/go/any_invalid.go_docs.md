# any_invalid.go

## File Metadata
- **Path**: `server/vendor/github.com/json-iterator/go/any_invalid.go`
- **Size**: 1,362 bytes
- **Language**: go
- **Lines**: 82

## Source Code

```go
package jsoniter

import "fmt"

type invalidAny struct {
	baseAny
	err error
}

func newInvalidAny(path []interface{}) *invalidAny {
	return &invalidAny{baseAny{}, fmt.Errorf("%v not found", path)}
}

func (any *invalidAny) LastError() error {
	return any.err
}

func (any *invalidAny) ValueType() ValueType {
	return InvalidValue
}

func (any *invalidAny) MustBeValid() Any {
	panic(any.err)
}

func (any *invalidAny) ToBool() bool {
	return false
}

func (any *invalidAny) ToInt() int {
	return 0
}

func (any *invalidAny) ToInt32() int32 {
	return 0
}

func (any *invalidAny) ToInt64() int64 {
	return 0
}

func (any *invalidAny) ToUint() uint {
	return 0
}

func (any *invalidAny) ToUint32() uint32 {
	return 0
}

func (any *invalidAny) ToUint64() uint64 {
	return 0
}

func (any *invalidAny) ToFloat32() float32 {
	return 0
}

func (any *invalidAny) ToFloat64() float64 {
	return 0
}

func (any *invalidAny) ToString() string {
	return ""
}

func (any *invalidAny) WriteTo(stream *Stream) {
}

func (any *invalidAny) Get(path ...interface{}) Any {
	if any.err == nil {
		return &invalidAny{baseAny{}, fmt.Errorf("get %v from invalid", path)}
	}
	return &invalidAny{baseAny{}, fmt.Errorf("%v, get %v from invalid", any.err, path)}
}

func (any *invalidAny) Parse() *Iterator {
	return nil
}

func (any *invalidAny) GetInterface() interface{} {
	return nil
}

```



## Overview

This is a go file.

This file contains 82 lines of go code.

## Detailed Analysis

**Types**: invalidAny

**Functions**: newInvalidAny, LastError, ValueType, MustBeValid, ToBool, ToInt, ToInt32, ToInt64, ToUint, ToUint32, ToUint64, ToFloat32, ToFloat64, ToString, WriteTo, Get, Parse, GetInterface

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

