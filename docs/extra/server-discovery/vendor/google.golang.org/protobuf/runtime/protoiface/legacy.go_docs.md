# legacy.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/runtime/protoiface/legacy.go`
- **Size**: 321 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package protoiface

type MessageV1 interface {
	Reset()
	String() string
	ProtoMessage()
}

type ExtensionRangeV1 struct {
	Start, End int32 // both inclusive
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.

This file contains 15 lines of go code.

## Detailed Analysis

**Types**: MessageV1, ExtensionRangeV1

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

