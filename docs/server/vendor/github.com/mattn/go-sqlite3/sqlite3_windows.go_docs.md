# sqlite3_windows.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_windows.go`
- **Size**: 404 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build windows
// +build windows

package sqlite3

/*
#cgo CFLAGS: -I.
#cgo CFLAGS: -fno-stack-check
#cgo CFLAGS: -fno-stack-protector
#cgo CFLAGS: -mno-stack-arg-probe
#cgo windows,386 CFLAGS: -D_USE_32BIT_TIME_T
*/
import "C"

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build windows
+build windows

cgo CFLAGS: -I.
cgo CFLAGS: -fno-stack-check
cgo CFLAGS: -fno-stack-protector
cgo CFLAGS: -mno-stack-arg-probe
cgo windows,386 CFLAGS: -D_USE_32BIT_TIME_T

This file contains 18 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

