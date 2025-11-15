# open_mode_bsd.go

## File Metadata
- **Path**: `server/vendor/github.com/fsnotify/fsnotify/open_mode_bsd.go`
- **Size**: 373 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2013 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build freebsd || openbsd || netbsd || dragonfly
// +build freebsd openbsd netbsd dragonfly

package fsnotify

import "golang.org/x/sys/unix"

const openMode = unix.O_NONBLOCK | unix.O_RDONLY | unix.O_CLOEXEC

```



## Overview

Copyright 2013 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build freebsd || openbsd || netbsd || dragonfly
+build freebsd openbsd netbsd dragonfly

This file contains 12 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

