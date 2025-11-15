# sysvshm_unix_other.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/sysvshm_unix_other.go`
- **Size**: 398 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
// Copyright 2021 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build darwin && !ios

package unix

// SysvShmCtl performs control operations on the shared memory segment
// specified by id.
func SysvShmCtl(id, cmd int, desc *SysvShmDesc) (result int, err error) {
	return shmctl(id, cmd, desc)
}

```



## Overview

Copyright 2021 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build darwin && !ios
SysvShmCtl performs control operations on the shared memory segment
specified by id.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: SysvShmCtl

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

