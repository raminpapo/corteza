# slice.go

## File Metadata
- **Path**: `server/vendor/github.com/brianvoe/gofakeit/v6/slice.go`
- **Size**: 442 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package gofakeit

import (
	"math/rand"
	"reflect"
)

// Slice fills built-in types and exported fields of a struct with random data.
func Slice(v interface{}) { sliceFunc(globalFaker.Rand, v) }

// Slice fills built-in types and exported fields of a struct with random data.
func (f *Faker) Slice(v interface{}) { sliceFunc(f.Rand, v) }

func sliceFunc(ra *rand.Rand, v interface{}) {
	r(ra, reflect.TypeOf(v), reflect.ValueOf(v), "", -1)
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: Slice, Slice, sliceFunc

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

