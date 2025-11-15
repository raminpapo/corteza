# env_unix.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/env_unix.go`
- **Size**: 645 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
// Copyright 2010 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris || zos

// Unix environment variables.

package unix

import "syscall"

func Getenv(key string) (value string, found bool) {
	return syscall.Getenv(key)
}

func Setenv(key, value string) error {
	return syscall.Setenv(key, value)
}

func Clearenv() {
	syscall.Clearenv()
}

func Environ() []string {
	return syscall.Environ()
}

func Unsetenv(key string) error {
	return syscall.Unsetenv(key)
}

```



## Overview

Copyright 2010 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || darwin || dragonfly || freebsd || linux || netbsd || openbsd || solaris || zos
Unix environment variables.

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: Getenv, Setenv, Clearenv, Environ, Unsetenv

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

