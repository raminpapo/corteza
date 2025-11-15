# str.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/plan9/str.go`
- **Size**: 500 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// Copyright 2009 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build plan9

package plan9

func itoa(val int) string { // do it here rather than with fmt to avoid dependency
	if val < 0 {
		return "-" + itoa(-val)
	}
	var buf [32]byte // big enough for int64
	i := len(buf) - 1
	for val >= 10 {
		buf[i] = byte(val%10 + '0')
		i--
		val /= 10
	}
	buf[i] = byte(val + '0')
	return string(buf[i:])
}

```



## Overview

Copyright 2009 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build plan9

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: itoa

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

