# sqlite3_load_extension_omit.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_load_extension_omit.go`
- **Size**: 625 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build sqlite_omit_load_extension
// +build sqlite_omit_load_extension

package sqlite3

/*
#cgo CFLAGS: -DSQLITE_OMIT_LOAD_EXTENSION
*/
import "C"
import (
	"errors"
)

func (c *SQLiteConn) loadExtensions(extensions []string) error {
	return errors.New("Extensions have been disabled for static builds")
}

func (c *SQLiteConn) LoadExtension(lib string, entry string) error {
	return errors.New("Extensions have been disabled for static builds")
}

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build sqlite_omit_load_extension
+build sqlite_omit_load_extension

cgo CFLAGS: -DSQLITE_OMIT_LOAD_EXTENSION

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: loadExtensions, LoadExtension

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

