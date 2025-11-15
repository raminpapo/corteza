# location.go

## File Metadata
- **Path**: `server/vendor/github.com/mitchellh/reflectwalk/location.go`
- **Size**: 213 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package reflectwalk

//go:generate stringer -type=Location location.go

type Location uint

const (
	None Location = iota
	Map
	MapKey
	MapValue
	Slice
	SliceElem
	Array
	ArrayElem
	Struct
	StructField
	WalkLoc
)

```



## Overview

go:generate stringer -type=Location location.go

This file contains 19 lines of go code.

## Detailed Analysis

**Types**: Location

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

