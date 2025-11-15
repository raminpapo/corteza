# syscall_hurd_386.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_hurd_386.go`
- **Size**: 447 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
// Copyright 2022 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build 386 && hurd

package unix

const (
	TIOCGETA = 0x62251713
)

type Winsize struct {
	Row    uint16
	Col    uint16
	Xpixel uint16
	Ypixel uint16
}

type Termios struct {
	Iflag  uint32
	Oflag  uint32
	Cflag  uint32
	Lflag  uint32
	Cc     [20]uint8
	Ispeed int32
	Ospeed int32
}

```



## Overview

Copyright 2022 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build 386 && hurd

This file contains 28 lines of go code.

## Detailed Analysis

**Types**: Winsize, Termios

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

