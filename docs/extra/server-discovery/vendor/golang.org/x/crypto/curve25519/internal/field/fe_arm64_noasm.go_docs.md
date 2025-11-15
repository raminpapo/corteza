# fe_arm64_noasm.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/golang.org/x/crypto/curve25519/internal/field/fe_arm64_noasm.go`
- **Size**: 297 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright (c) 2021 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !arm64 || !gc || purego

package field

func (v *Element) carryPropagate() *Element {
	return v.carryPropagateGeneric()
}

```



## Overview

Copyright (c) 2021 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !arm64 || !gc || purego

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: carryPropagate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

