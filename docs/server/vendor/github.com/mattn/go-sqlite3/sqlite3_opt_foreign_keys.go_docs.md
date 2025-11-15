# sqlite3_opt_foreign_keys.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_foreign_keys.go`
- **Size**: 391 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
// Copyright (C) 2018 G.J.R. Timmer <gjr.timmer@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build sqlite_foreign_keys
// +build sqlite_foreign_keys

package sqlite3

/*
#cgo CFLAGS: -DSQLITE_DEFAULT_FOREIGN_KEYS=1
#cgo LDFLAGS: -lm
*/
import "C"

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
Copyright (C) 2018 G.J.R. Timmer <gjr.timmer@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build sqlite_foreign_keys
+build sqlite_foreign_keys

cgo CFLAGS: -DSQLITE_DEFAULT_FOREIGN_KEYS=1
cgo LDFLAGS: -lm

This file contains 16 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

