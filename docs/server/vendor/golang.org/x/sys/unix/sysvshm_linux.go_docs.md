# sysvshm_linux.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/sysvshm_linux.go`
- **Size**: 521 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// Copyright 2021 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux

package unix

import "runtime"

// SysvShmCtl performs control operations on the shared memory segment
// specified by id.
func SysvShmCtl(id, cmd int, desc *SysvShmDesc) (result int, err error) {
	if runtime.GOARCH == "arm" ||
		runtime.GOARCH == "mips64" || runtime.GOARCH == "mips64le" {
		cmd |= ipc_64
	}

	return shmctl(id, cmd, desc)
}

```



## Overview

Copyright 2021 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux
SysvShmCtl performs control operations on the shared memory segment
specified by id.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: SysvShmCtl

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

