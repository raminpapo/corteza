# strings_pure.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/google.golang.org/protobuf/internal/strs/strings_pure.go`
- **Size**: 616 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build purego || appengine
// +build purego appengine

package strs

import pref "google.golang.org/protobuf/reflect/protoreflect"

func UnsafeString(b []byte) string {
	return string(b)
}

func UnsafeBytes(s string) []byte {
	return []byte(s)
}

type Builder struct{}

func (*Builder) AppendFullName(prefix pref.FullName, name pref.Name) pref.FullName {
	return prefix.Append(name)
}

func (*Builder) MakeString(b []byte) string {
	return string(b)
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build purego || appengine
+build purego appengine

This file contains 28 lines of go code.

## Detailed Analysis

**Types**: Builder

**Functions**: UnsafeString, UnsafeBytes, AppendFullName, MakeString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

