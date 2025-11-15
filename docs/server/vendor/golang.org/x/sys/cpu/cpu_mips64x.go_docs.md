# cpu_mips64x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_mips64x.go`
- **Size**: 320 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build mips64 || mips64le

package cpu

const cacheLineSize = 32

func initOptions() {
	options = []option{
		{Name: "msa", Feature: &MIPS64X.HasMSA},
	}
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build mips64 || mips64le

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: initOptions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

