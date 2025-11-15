# detect_ref.go

## File Metadata
- **Path**: `server/vendor/github.com/klauspost/cpuid/detect_ref.go`
- **Size**: 449 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
// Copyright (c) 2015 Klaus Post, released under MIT License. See LICENSE file.

// +build !amd64,!386 gccgo

package cpuid

func initCPU() {
	cpuid = func(op uint32) (eax, ebx, ecx, edx uint32) {
		return 0, 0, 0, 0
	}

	cpuidex = func(op, op2 uint32) (eax, ebx, ecx, edx uint32) {
		return 0, 0, 0, 0
	}

	xgetbv = func(index uint32) (eax, edx uint32) {
		return 0, 0
	}

	rdtscpAsm = func() (eax, ebx, ecx, edx uint32) {
		return 0, 0, 0, 0
	}
}

```



## Overview

Copyright (c) 2015 Klaus Post, released under MIT License. See LICENSE file.
+build !amd64,!386 gccgo

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: initCPU

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

