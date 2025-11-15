# safe_struct.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/modern-go/reflect2/safe_struct.go`
- **Size**: 781 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package reflect2

type safeStructType struct {
	safeType
}

func (type2 *safeStructType) FieldByName(name string) StructField {
	field, found := type2.Type.FieldByName(name)
	if !found {
		panic("field " + name + " not found")
	}
	return &safeField{StructField: field}
}

func (type2 *safeStructType) Field(i int) StructField {
	return &safeField{StructField: type2.Type.Field(i)}
}

func (type2 *safeStructType) FieldByIndex(index []int) StructField {
	return &safeField{StructField: type2.Type.FieldByIndex(index)}
}

func (type2 *safeStructType) FieldByNameFunc(match func(string) bool) StructField {
	field, found := type2.Type.FieldByNameFunc(match)
	if !found {
		panic("field match condition not found in " + type2.Type.String())
	}
	return &safeField{StructField: field}
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Types**: safeStructType

**Functions**: FieldByName, Field, FieldByIndex, FieldByNameFunc

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

