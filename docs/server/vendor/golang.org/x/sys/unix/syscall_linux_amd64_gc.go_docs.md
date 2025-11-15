# syscall_linux_amd64_gc.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_linux_amd64_gc.go`
- **Size**: 290 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2016 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build amd64 && linux && gc

package unix

import "syscall"

//go:noescape
func gettimeofday(tv *Timeval) (err syscall.Errno)

```



## Overview

Copyright 2016 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build amd64 && linux && gc
go:noescape

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: gettimeofday

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

