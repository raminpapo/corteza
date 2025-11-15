# sqlite3_opt_secure_delete_fast.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_secure_delete_fast.go`
- **Size**: 399 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
// Copyright (C) 2018 G.J.R. Timmer <gjr.timmer@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build sqlite_secure_delete_fast
// +build sqlite_secure_delete_fast

package sqlite3

/*
#cgo CFLAGS: -DSQLITE_SECURE_DELETE=FAST
#cgo LDFLAGS: -lm
*/
import "C"

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
Copyright (C) 2018 G.J.R. Timmer <gjr.timmer@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build sqlite_secure_delete_fast
+build sqlite_secure_delete_fast

cgo CFLAGS: -DSQLITE_SECURE_DELETE=FAST
cgo LDFLAGS: -lm

This file contains 16 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

