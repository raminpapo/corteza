# race.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/race.go`
- **Size**: 629 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
// Copyright 2012 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build (darwin && race) || (linux && race) || (freebsd && race)

package unix

import (
	"runtime"
	"unsafe"
)

const raceenabled = true

func raceAcquire(addr unsafe.Pointer) {
	runtime.RaceAcquire(addr)
}

func raceReleaseMerge(addr unsafe.Pointer) {
	runtime.RaceReleaseMerge(addr)
}

func raceReadRange(addr unsafe.Pointer, len int) {
	runtime.RaceReadRange(addr, len)
}

func raceWriteRange(addr unsafe.Pointer, len int) {
	runtime.RaceWriteRange(addr, len)
}

```



## Overview

Copyright 2012 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build (darwin && race) || (linux && race) || (freebsd && race)

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: raceAcquire, raceReleaseMerge, raceReadRange, raceWriteRange

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

