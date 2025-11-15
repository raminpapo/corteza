# cpu_linux.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_linux.go`
- **Size**: 322 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !386 && !amd64 && !amd64p32 && !arm64

package cpu

func archInit() {
	if err := readHWCAP(); err != nil {
		return
	}
	doinit()
	Initialized = true
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !386 && !amd64 && !amd64p32 && !arm64

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: archInit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

