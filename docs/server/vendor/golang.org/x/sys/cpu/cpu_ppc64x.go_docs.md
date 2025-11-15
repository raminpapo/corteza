# cpu_ppc64x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_ppc64x.go`
- **Size**: 360 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build ppc64 || ppc64le

package cpu

const cacheLineSize = 128

func initOptions() {
	options = []option{
		{Name: "darn", Feature: &PPC64.HasDARN},
		{Name: "scv", Feature: &PPC64.HasSCV},
	}
}

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build ppc64 || ppc64le

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: initOptions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

