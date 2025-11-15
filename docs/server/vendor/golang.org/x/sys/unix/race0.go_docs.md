# race0.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/race0.go`
- **Size**: 553 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
// Copyright 2012 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || (darwin && !race) || (linux && !race) || (freebsd && !race) || netbsd || openbsd || solaris || dragonfly || zos

package unix

import (
	"unsafe"
)

const raceenabled = false

func raceAcquire(addr unsafe.Pointer) {
}

func raceReleaseMerge(addr unsafe.Pointer) {
}

func raceReadRange(addr unsafe.Pointer, len int) {
}

func raceWriteRange(addr unsafe.Pointer, len int) {
}

```



## Overview

Copyright 2012 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || (darwin && !race) || (linux && !race) || (freebsd && !race) || netbsd || openbsd || solaris || dragonfly || zos

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: raceAcquire, raceReleaseMerge, raceReadRange, raceWriteRange

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

