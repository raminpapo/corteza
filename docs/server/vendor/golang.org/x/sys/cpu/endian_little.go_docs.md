# endian_little.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/endian_little.go`
- **Size**: 433 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
// Copyright 2023 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build 386 || amd64 || amd64p32 || alpha || arm || arm64 || loong64 || mipsle || mips64le || mips64p32le || nios2 || ppc64le || riscv || riscv64 || sh || wasm

package cpu

// IsBigEndian records whether the GOARCH's byte order is big endian.
const IsBigEndian = false

```



## Overview

Copyright 2023 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build 386 || amd64 || amd64p32 || alpha || arm || arm64 || loong64 || mipsle || mips64le || mips64p32le || nios2 || ppc64le || riscv || riscv64 || sh || wasm
IsBigEndian records whether the GOARCH's byte order is big endian.

This file contains 10 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

