# runtime_auxv_go121.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/runtime_auxv_go121.go`
- **Size**: 357 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
// Copyright 2023 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build go1.21

package cpu

import (
	_ "unsafe" // for linkname
)

//go:linkname runtime_getAuxv runtime.getAuxv
func runtime_getAuxv() []uintptr

func init() {
	getAuxvFn = runtime_getAuxv
}

```



## Overview

Copyright 2023 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build go1.21

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: runtime_getAuxv, init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

