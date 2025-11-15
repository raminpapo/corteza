# asm_aix_ppc64.s

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/asm_aix_ppc64.s`
- **Size**: 407 bytes
- **Language**: text
- **Lines**: 17

## Source Code

```text
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build gc

#include "textflag.h"

//
// System calls for ppc64, AIX are implemented in runtime/syscall_aix.go
//

TEXT ·syscall6(SB),NOSPLIT,$0-88
	JMP	syscall·syscall6(SB)

TEXT ·rawSyscall6(SB),NOSPLIT,$0-88
	JMP	syscall·rawSyscall6(SB)

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build gc
include "textflag.h"

System calls for ppc64, AIX are implemented in runtime/syscall_aix.go


This file contains 17 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

