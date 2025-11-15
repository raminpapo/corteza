# fe_arm64.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/golang.org/x/crypto/curve25519/internal/field/fe_arm64.go`
- **Size**: 338 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright (c) 2020 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build arm64 && gc && !purego

package field

//go:noescape
func carryPropagate(v *Element)

func (v *Element) carryPropagate() *Element {
	carryPropagate(v)
	return v
}

```



## Overview

Copyright (c) 2020 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build arm64 && gc && !purego
go:noescape

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: carryPropagate, carryPropagate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

