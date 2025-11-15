# cpu_gc_x86.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_gc_x86.go`
- **Size**: 499 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build (386 || amd64 || amd64p32) && gc

package cpu

// cpuid is implemented in cpu_x86.s for gc compiler
// and in cpu_gccgo.c for gccgo.
func cpuid(eaxArg, ecxArg uint32) (eax, ebx, ecx, edx uint32)

// xgetbv with ecx = 0 is implemented in cpu_x86.s for gc compiler
// and in cpu_gccgo.c for gccgo.
func xgetbv() (eax, edx uint32)

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build (386 || amd64 || amd64p32) && gc
cpuid is implemented in cpu_x86.s for gc compiler
and in cpu_gccgo.c for gccgo.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: cpuid, xgetbv

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

