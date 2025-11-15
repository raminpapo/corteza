# cpu_other_mips64x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_other_mips64x.go`
- **Size**: 256 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !linux && (mips64 || mips64le)

package cpu

func archInit() {
	Initialized = true
}

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !linux && (mips64 || mips64le)

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: archInit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

