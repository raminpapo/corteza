# md5-server_fallback.go

## File Metadata
- **Path**: `server/vendor/github.com/minio/md5-simd/md5-server_fallback.go`
- **Size**: 332 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
//+build !amd64 appengine !gc noasm

// Copyright (c) 2020 MinIO Inc. All rights reserved.
// Use of this source code is governed by a license that can be
// found in the LICENSE file.

package md5simd

// NewServer - Create new object for parallel processing handling
func NewServer() *fallbackServer {
	return &fallbackServer{}
}

```



## Overview

+build !amd64 appengine !gc noasm
Copyright (c) 2020 MinIO Inc. All rights reserved.
Use of this source code is governed by a license that can be
found in the LICENSE file.
NewServer - Create new object for parallel processing handling

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: NewServer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

