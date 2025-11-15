# runtime_auxv.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/runtime_auxv.go`
- **Size**: 393 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright 2023 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package cpu

// getAuxvFn is non-nil on Go 1.21+ (via runtime_auxv_go121.go init)
// on platforms that use auxv.
var getAuxvFn func() []uintptr

func getAuxv() []uintptr {
	if getAuxvFn == nil {
		return nil
	}
	return getAuxvFn()
}

```



## Overview

Copyright 2023 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
getAuxvFn is non-nil on Go 1.21+ (via runtime_auxv_go121.go init)
on platforms that use auxv.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: getAuxv

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

