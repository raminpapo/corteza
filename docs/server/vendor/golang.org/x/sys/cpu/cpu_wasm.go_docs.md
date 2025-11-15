# cpu_wasm.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_wasm.go`
- **Size**: 439 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build wasm

package cpu

// We're compiling the cpu package for an unknown (software-abstracted) CPU.
// Make CacheLinePad an empty struct and hope that the usual struct alignment
// rules are good enough.

const cacheLineSize = 0

func initOptions() {}

func archInit() {}

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build wasm
We're compiling the cpu package for an unknown (software-abstracted) CPU.
Make CacheLinePad an empty struct and hope that the usual struct alignment
rules are good enough.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: initOptions, archInit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

