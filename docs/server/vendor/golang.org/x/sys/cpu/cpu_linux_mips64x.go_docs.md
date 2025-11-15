# cpu_linux_mips64x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_linux_mips64x.go`
- **Size**: 480 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// Copyright 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux && (mips64 || mips64le)

package cpu

// HWCAP bits. These are exposed by the Linux kernel 5.4.
const (
	// CPU features
	hwcap_MIPS_MSA = 1 << 1
)

func doinit() {
	// HWCAP feature bits
	MIPS64X.HasMSA = isSet(hwCap, hwcap_MIPS_MSA)
}

func isSet(hwc uint, value uint) bool {
	return hwc&value != 0
}

```



## Overview

Copyright 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux && (mips64 || mips64le)
HWCAP bits. These are exposed by the Linux kernel 5.4.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: doinit, isSet

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

