# ptrace_ios.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/ptrace_ios.go`
- **Size**: 284 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build ios

package unix

func ptrace(request int, pid int, addr uintptr, data uintptr) (err error) {
	return ENOTSUP
}

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build ios

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: ptrace

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

