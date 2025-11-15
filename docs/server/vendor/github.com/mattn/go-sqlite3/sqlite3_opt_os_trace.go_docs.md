# sqlite3_opt_os_trace.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_os_trace.go`
- **Size**: 338 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright (C) 2022 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build sqlite_os_trace
// +build sqlite_os_trace

package sqlite3

/*
#cgo CFLAGS: -DSQLITE_FORCE_OS_TRACE=1
#cgo CFLAGS: -DSQLITE_DEBUG_OS_TRACE=1
*/
import "C"

```



## Overview

Copyright (C) 2022 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build sqlite_os_trace
+build sqlite_os_trace

cgo CFLAGS: -DSQLITE_FORCE_OS_TRACE=1
cgo CFLAGS: -DSQLITE_DEBUG_OS_TRACE=1

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

