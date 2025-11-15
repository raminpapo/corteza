# detect_intel.go

## File Metadata
- **Path**: `server/vendor/github.com/klauspost/cpuid/detect_intel.go`
- **Size**: 445 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// Copyright (c) 2015 Klaus Post, released under MIT License. See LICENSE file.

// +build 386,!gccgo amd64,!gccgo

package cpuid

func asmCpuid(op uint32) (eax, ebx, ecx, edx uint32)
func asmCpuidex(op, op2 uint32) (eax, ebx, ecx, edx uint32)
func asmXgetbv(index uint32) (eax, edx uint32)
func asmRdtscpAsm() (eax, ebx, ecx, edx uint32)

func initCPU() {
	cpuid = asmCpuid
	cpuidex = asmCpuidex
	xgetbv = asmXgetbv
	rdtscpAsm = asmRdtscpAsm
}

```



## Overview

Copyright (c) 2015 Klaus Post, released under MIT License. See LICENSE file.
+build 386,!gccgo amd64,!gccgo

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: asmCpuid, asmCpuidex, asmXgetbv, asmRdtscpAsm, initCPU

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

