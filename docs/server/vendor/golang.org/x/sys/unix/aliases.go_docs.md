# aliases.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/aliases.go`
- **Size**: 396 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build (aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris || zos) && go1.9

package unix

import "syscall"

type Signal = syscall.Signal
type Errno = syscall.Errno
type SysProcAttr = syscall.SysProcAttr

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build (aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris || zos) && go1.9

This file contains 13 lines of go code.

## Detailed Analysis

**Types**: Signal, Errno, SysProcAttr

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

