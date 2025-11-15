# util.go

## File Metadata
- **Path**: `server/vendor/github.com/valyala/fastjson/util.go`
- **Size**: 520 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package fastjson

import (
	"reflect"
	"unsafe"
)

func b2s(b []byte) string {
	return *(*string)(unsafe.Pointer(&b))
}

func s2b(s string) (b []byte) {
	strh := (*reflect.StringHeader)(unsafe.Pointer(&s))
	sh := (*reflect.SliceHeader)(unsafe.Pointer(&b))
	sh.Data = strh.Data
	sh.Len = strh.Len
	sh.Cap = strh.Len
	return b
}

const maxStartEndStringLen = 80

func startEndString(s string) string {
	if len(s) <= maxStartEndStringLen {
		return s
	}
	start := s[:40]
	end := s[len(s)-40:]
	return start + "..." + end
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: b2s, s2b, startEndString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

