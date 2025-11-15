# gccgo_linux_amd64.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/gccgo_linux_amd64.go`
- **Size**: 436 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// Copyright 2015 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build gccgo && linux && amd64

package unix

import "syscall"

//extern gettimeofday
func realGettimeofday(*Timeval, *byte) int32

func gettimeofday(tv *Timeval) (err syscall.Errno) {
	r := realGettimeofday(tv, nil)
	if r < 0 {
		return syscall.GetErrno()
	}
	return 0
}

```



## Overview

Copyright 2015 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build gccgo && linux && amd64
extern gettimeofday

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: realGettimeofday, gettimeofday

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

