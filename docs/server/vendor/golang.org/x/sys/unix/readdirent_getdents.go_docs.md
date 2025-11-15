# readdirent_getdents.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/readdirent_getdents.go`
- **Size**: 401 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || dragonfly || freebsd || linux || netbsd || openbsd

package unix

// ReadDirent reads directory entries from fd and writes them into buf.
func ReadDirent(fd int, buf []byte) (n int, err error) {
	return Getdents(fd, buf)
}

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || dragonfly || freebsd || linux || netbsd || openbsd
ReadDirent reads directory entries from fd and writes them into buf.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: ReadDirent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

