# blamka_ref.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/crypto/argon2/blamka_ref.go`
- **Size**: 389 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2017 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !amd64 || purego || !gc

package argon2

func processBlock(out, in1, in2 *block) {
	processBlockGeneric(out, in1, in2, false)
}

func processBlockXOR(out, in1, in2 *block) {
	processBlockGeneric(out, in1, in2, true)
}

```



## Overview

Copyright 2017 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !amd64 || purego || !gc

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: processBlock, processBlockXOR

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

