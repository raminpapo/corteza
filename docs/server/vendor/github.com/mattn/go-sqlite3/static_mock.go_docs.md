# static_mock.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/static_mock.go`
- **Size**: 1,308 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
// Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build !cgo
// +build !cgo

package sqlite3

import (
	"database/sql"
	"database/sql/driver"
	"errors"
)

var errorMsg = errors.New("Binary was compiled with 'CGO_ENABLED=0', go-sqlite3 requires cgo to work. This is a stub")

func init() {
	sql.Register("sqlite3", &SQLiteDriver{})
}

type (
	SQLiteDriver struct {
		Extensions  []string
		ConnectHook func(*SQLiteConn) error
	}
	SQLiteConn struct{}
)

func (SQLiteDriver) Open(s string) (driver.Conn, error)                        { return nil, errorMsg }
func (c *SQLiteConn) RegisterAggregator(string, any, bool) error               { return errorMsg }
func (c *SQLiteConn) RegisterAuthorizer(func(int, string, string, string) int) {}
func (c *SQLiteConn) RegisterCollation(string, func(string, string) int) error { return errorMsg }
func (c *SQLiteConn) RegisterCommitHook(func() int)                            {}
func (c *SQLiteConn) RegisterFunc(string, any, bool) error                     { return errorMsg }
func (c *SQLiteConn) RegisterRollbackHook(func())                              {}
func (c *SQLiteConn) RegisterUpdateHook(func(int, string, string, int64))      {}

```



## Overview

Copyright (C) 2019 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build !cgo
+build !cgo

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: init, Open, RegisterAggregator, RegisterAuthorizer, RegisterCollation, RegisterCommitHook, RegisterFunc, RegisterRollbackHook, RegisterUpdateHook

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

