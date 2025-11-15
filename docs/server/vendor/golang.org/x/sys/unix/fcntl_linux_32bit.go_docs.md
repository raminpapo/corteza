# fcntl_linux_32bit.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/fcntl_linux_32bit.go`
- **Size**: 436 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2014 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build (linux && 386) || (linux && arm) || (linux && mips) || (linux && mipsle) || (linux && ppc)

package unix

func init() {
	// On 32-bit Linux systems, the fcntl syscall that matches Go's
	// Flock_t type is SYS_FCNTL64, not SYS_FCNTL.
	fcntl64Syscall = SYS_FCNTL64
}

```



## Overview

Copyright 2014 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build (linux && 386) || (linux && arm) || (linux && mips) || (linux && mipsle) || (linux && ppc)

This file contains 13 lines of go code.

## Detailed Analysis

**Types**: is

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

