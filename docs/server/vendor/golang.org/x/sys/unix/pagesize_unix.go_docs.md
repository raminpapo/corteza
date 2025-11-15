# pagesize_unix.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/pagesize_unix.go`
- **Size**: 389 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2017 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris

// For Unix, get the pagesize from the runtime.

package unix

import "syscall"

func Getpagesize() int {
	return syscall.Getpagesize()
}

```



## Overview

Copyright 2017 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris
For Unix, get the pagesize from the runtime.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: Getpagesize

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

