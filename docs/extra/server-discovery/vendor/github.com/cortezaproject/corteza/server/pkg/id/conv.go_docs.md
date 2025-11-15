# conv.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/id/conv.go`
- **Size**: 461 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package id

import "strconv"

func Strings(ii ...uint64) []string {
	ss := make([]string, len(ii))
	for i, v := range ii {
		ss[i] = String(v)
	}
	return ss
}

func String(i uint64) string {
	return strconv.FormatUint(i, 10)
}

func Uints(ss ...string) []uint64 {
	uu := make([]uint64, len(ss))
	for i, s := range ss {
		uu[i] = Uint(s)
	}
	return uu
}

func Uint(s string) uint64 {
	if s == "" {
		return 0
	}
	i, _ := strconv.ParseUint(s, 10, 64)
	return i
}

```



## Overview

This is a go file.

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: Strings, String, Uints, Uint

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

