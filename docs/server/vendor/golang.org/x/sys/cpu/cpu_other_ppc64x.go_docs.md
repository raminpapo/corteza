# cpu_other_ppc64x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_other_ppc64x.go`
- **Size**: 285 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2022 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !aix && !linux && (ppc64 || ppc64le)

package cpu

func archInit() {
	PPC64.IsPOWER8 = true
	Initialized = true
}

```



## Overview

Copyright 2022 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !aix && !linux && (ppc64 || ppc64le)

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: archInit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

