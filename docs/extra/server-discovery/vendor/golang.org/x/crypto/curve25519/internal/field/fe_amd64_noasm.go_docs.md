# fe_amd64_noasm.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/golang.org/x/crypto/curve25519/internal/field/fe_amd64_noasm.go`
- **Size**: 326 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright (c) 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !amd64 || !gc || purego

package field

func feMul(v, x, y *Element) { feMulGeneric(v, x, y) }

func feSquare(v, x *Element) { feSquareGeneric(v, x) }

```



## Overview

Copyright (c) 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !amd64 || !gc || purego

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: feMul, feSquare

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

