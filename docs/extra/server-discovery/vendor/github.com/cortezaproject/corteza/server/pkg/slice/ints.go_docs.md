# ints.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/slice/ints.go`
- **Size**: 616 bytes
- **Language**: go
- **Lines**: 42

## Source Code

```go
package slice

import (
	"bytes"
	"strconv"
)

type (
	// UInt64s represents slice of uint64 with some extra powers:
	//  - encodes (JSON) uint64s as strings
	UInt64s []uint64
)

func HasUint64(ss []uint64, s uint64) bool {
	for _, value := range ss {
		if value == s {
			return true
		}
	}

	return false
}

func (uu UInt64s) MarshalJSON() ([]byte, error) {
	var (
		buf = bytes.Buffer{}
	)

	buf.WriteByte('[')
	for i, u := range uu {
		if i > 0 {
			buf.WriteByte(',')
		}

		buf.WriteByte('"')
		buf.WriteString(strconv.FormatUint(u, 10))
		buf.WriteByte('"')
	}
	buf.WriteByte(']')

	return buf.Bytes(), nil
}

```



## Overview

This is a go file.

This file contains 42 lines of go code.

## Detailed Analysis

**Functions**: HasUint64, MarshalJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

