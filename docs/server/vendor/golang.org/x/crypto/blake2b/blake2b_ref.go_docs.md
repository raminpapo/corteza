# blake2b_ref.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/crypto/blake2b/blake2b_ref.go`
- **Size**: 328 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2016 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !amd64 || purego || !gc

package blake2b

func hashBlocks(h *[8]uint64, c *[2]uint64, flag uint64, blocks []byte) {
	hashBlocksGeneric(h, c, flag, blocks)
}

```



## Overview

Copyright 2016 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !amd64 || purego || !gc

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: hashBlocks

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

