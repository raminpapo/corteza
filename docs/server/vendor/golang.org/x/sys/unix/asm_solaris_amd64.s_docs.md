# asm_solaris_amd64.s

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/asm_solaris_amd64.s`
- **Size**: 423 bytes
- **Language**: text
- **Lines**: 17

## Source Code

```text
// Copyright 2014 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build gc

#include "textflag.h"

//
// System calls for amd64, Solaris are implemented in runtime/syscall_solaris.go
//

TEXT ·sysvicall6(SB),NOSPLIT,$0-88
	JMP	syscall·sysvicall6(SB)

TEXT ·rawSysvicall6(SB),NOSPLIT,$0-88
	JMP	syscall·rawSysvicall6(SB)

```



## Overview

Copyright 2014 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build gc
include "textflag.h"

System calls for amd64, Solaris are implemented in runtime/syscall_solaris.go


This file contains 17 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

