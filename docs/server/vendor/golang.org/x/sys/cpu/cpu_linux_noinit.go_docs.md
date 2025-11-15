# cpu_linux_noinit.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_linux_noinit.go`
- **Size**: 282 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux && !arm && !arm64 && !mips64 && !mips64le && !ppc64 && !ppc64le && !s390x

package cpu

func doinit() {}

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux && !arm && !arm64 && !mips64 && !mips64le && !ppc64 && !ppc64le && !s390x

This file contains 9 lines of go code.

## Detailed Analysis

**Functions**: doinit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

