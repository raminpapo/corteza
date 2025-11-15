# enum.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/internal/impl/enum.go`
- **Size**: 594 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package impl

import (
	"reflect"

	"google.golang.org/protobuf/reflect/protoreflect"
)

type EnumInfo struct {
	GoReflectType reflect.Type // int32 kind
	Desc          protoreflect.EnumDescriptor
}

func (t *EnumInfo) New(n protoreflect.EnumNumber) protoreflect.Enum {
	return reflect.ValueOf(n).Convert(t.GoReflectType).Interface().(protoreflect.Enum)
}
func (t *EnumInfo) Descriptor() protoreflect.EnumDescriptor { return t.Desc }

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.

This file contains 21 lines of go code.

## Detailed Analysis

**Types**: EnumInfo

**Functions**: New, Descriptor

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

