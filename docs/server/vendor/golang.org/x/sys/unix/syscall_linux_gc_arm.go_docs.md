# syscall_linux_gc_arm.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_linux_gc_arm.go`
- **Size**: 411 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2009 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build arm && gc && linux

package unix

import "syscall"

// Underlying system call writes to newoffset via pointer.
// Implemented in assembly to avoid allocation.
func seek(fd int, offset int64, whence int) (newoffset int64, err syscall.Errno)

```



## Overview

Copyright 2009 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build arm && gc && linux
Underlying system call writes to newoffset via pointer.
Implemented in assembly to avoid allocation.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: seek

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

