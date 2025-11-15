# sqlite3_other.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_other.go`
- **Size**: 396 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build !windows
// +build !windows

package sqlite3

/*
#cgo CFLAGS: -I.
#cgo linux LDFLAGS: -ldl
#cgo linux,ppc LDFLAGS: -lpthread
#cgo linux,ppc64 LDFLAGS: -lpthread
#cgo linux,ppc64le LDFLAGS: -lpthread
*/
import "C"

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build !windows
+build !windows

cgo CFLAGS: -I.
cgo linux LDFLAGS: -ldl
cgo linux,ppc LDFLAGS: -lpthread
cgo linux,ppc64 LDFLAGS: -lpthread
cgo linux,ppc64le LDFLAGS: -lpthread

This file contains 18 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

