# proto_methods.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/proto/proto_methods.go`
- **Size**: 523 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

// The protoreflect build tag disables use of fast-path methods.
//go:build !protoreflect
// +build !protoreflect

package proto

import (
	"google.golang.org/protobuf/reflect/protoreflect"
	"google.golang.org/protobuf/runtime/protoiface"
)

const hasProtoMethods = true

func protoMethods(m protoreflect.Message) *protoiface.Methods {
	return m.ProtoMethods()
}

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
The protoreflect build tag disables use of fast-path methods.
go:build !protoreflect
+build !protoreflect

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: protoMethods

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

