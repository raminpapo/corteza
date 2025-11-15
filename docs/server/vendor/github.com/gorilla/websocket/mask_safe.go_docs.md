# mask_safe.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/websocket/mask_safe.go`
- **Size**: 360 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright 2016 The Gorilla WebSocket Authors. All rights reserved.  Use of
// this source code is governed by a BSD-style license that can be found in the
// LICENSE file.

//go:build appengine
// +build appengine

package websocket

func maskBytes(key [4]byte, pos int, b []byte) int {
	for i := range b {
		b[i] ^= key[pos&3]
		pos++
	}
	return pos & 3
}

```



## Overview

Copyright 2016 The Gorilla WebSocket Authors. All rights reserved.  Use of
this source code is governed by a BSD-style license that can be found in the
LICENSE file.
go:build appengine
+build appengine

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: maskBytes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

