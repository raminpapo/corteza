# codec_map_go112.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/internal/impl/codec_map_go112.go`
- **Size**: 300 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build go1.12
// +build go1.12

package impl

import "reflect"

func mapRange(v reflect.Value) *reflect.MapIter { return v.MapRange() }

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build go1.12
+build go1.12

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: mapRange

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

