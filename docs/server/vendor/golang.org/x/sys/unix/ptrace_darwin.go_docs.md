# ptrace_darwin.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/ptrace_darwin.go`
- **Size**: 315 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build darwin && !ios

package unix

func ptrace(request int, pid int, addr uintptr, data uintptr) error {
	return ptrace1(request, pid, addr, data)
}

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build darwin && !ios

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: ptrace

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

