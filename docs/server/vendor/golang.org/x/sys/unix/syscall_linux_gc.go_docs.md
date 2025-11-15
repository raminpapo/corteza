# syscall_linux_gc.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_linux_gc.go`
- **Size**: 495 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux && gc

package unix

// SyscallNoError may be used instead of Syscall for syscalls that don't fail.
func SyscallNoError(trap, a1, a2, a3 uintptr) (r1, r2 uintptr)

// RawSyscallNoError may be used instead of RawSyscall for syscalls that don't
// fail.
func RawSyscallNoError(trap, a1, a2, a3 uintptr) (r1, r2 uintptr)

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux && gc
SyscallNoError may be used instead of Syscall for syscalls that don't fail.

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: SyscallNoError, RawSyscallNoError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

