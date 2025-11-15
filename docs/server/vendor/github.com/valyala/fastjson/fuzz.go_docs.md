# fuzz.go

## File Metadata
- **Path**: `server/vendor/github.com/valyala/fastjson/fuzz.go`
- **Size**: 274 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// +build gofuzz

package fastjson

func Fuzz(data []byte) int {
	err := ValidateBytes(data)
	if err != nil {
		return 0
	}

	v := MustParseBytes(data)

	dst := make([]byte, 0)
	dst = v.MarshalTo(dst)

	err = ValidateBytes(dst)
	if err != nil {
		panic(err)
	}

	return 1
}

```



## Overview

+build gofuzz

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: Fuzz

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

