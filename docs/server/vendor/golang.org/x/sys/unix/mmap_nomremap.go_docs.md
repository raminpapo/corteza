# mmap_nomremap.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/mmap_nomremap.go`
- **Size**: 336 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2023 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || darwin || dragonfly || freebsd || openbsd || solaris

package unix

var mapper = &mmapper{
	active: make(map[*byte][]byte),
	mmap:   mmap,
	munmap: munmap,
}

```



## Overview

Copyright 2023 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || darwin || dragonfly || freebsd || openbsd || solaris

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

