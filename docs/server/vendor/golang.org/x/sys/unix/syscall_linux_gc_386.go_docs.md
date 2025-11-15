# syscall_linux_gc_386.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_linux_gc_386.go`
- **Size**: 585 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux && gc && 386

package unix

import "syscall"

// Underlying system call writes to newoffset via pointer.
// Implemented in assembly to avoid allocation.
func seek(fd int, offset int64, whence int) (newoffset int64, err syscall.Errno)

func socketcall(call int, a0, a1, a2, a3, a4, a5 uintptr) (n int, err syscall.Errno)
func rawsocketcall(call int, a0, a1, a2, a3, a4, a5 uintptr) (n int, err syscall.Errno)

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux && gc && 386
Underlying system call writes to newoffset via pointer.
Implemented in assembly to avoid allocation.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: seek, socketcall, rawsocketcall

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

