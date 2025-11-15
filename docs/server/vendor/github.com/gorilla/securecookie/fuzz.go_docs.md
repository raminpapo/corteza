# fuzz.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/securecookie/fuzz.go`
- **Size**: 413 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
// +build gofuzz

package securecookie

var hashKey = []byte("very-secret12345")
var blockKey = []byte("a-lot-secret1234")
var s = New(hashKey, blockKey)

type Cookie struct {
	B bool
	I int
	S string
}

func Fuzz(data []byte) int {
	datas := string(data)
	var c Cookie
	if err := s.Decode("fuzz", datas, &c); err != nil {
		return 0
	}
	if _, err := s.Encode("fuzz", c); err != nil {
		panic(err)
	}
	return 1
}

```



## Overview

+build gofuzz

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: Cookie

**Functions**: Fuzz

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

