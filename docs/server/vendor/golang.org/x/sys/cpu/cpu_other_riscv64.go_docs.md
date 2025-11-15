# cpu_other_riscv64.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_other_riscv64.go`
- **Size**: 243 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2022 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !linux && riscv64

package cpu

func archInit() {
	Initialized = true
}

```



## Overview

Copyright 2022 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !linux && riscv64

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: archInit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

