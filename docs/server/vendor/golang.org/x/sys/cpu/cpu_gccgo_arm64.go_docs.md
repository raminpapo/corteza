# cpu_gccgo_arm64.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_gccgo_arm64.go`
- **Size**: 299 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build gccgo

package cpu

func getisar0() uint64 { return 0 }
func getisar1() uint64 { return 0 }
func getpfr0() uint64  { return 0 }

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build gccgo

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: getisar0, getisar1, getpfr0

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

