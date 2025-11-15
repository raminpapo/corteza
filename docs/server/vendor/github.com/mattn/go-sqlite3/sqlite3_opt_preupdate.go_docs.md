# sqlite3_opt_preupdate.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_preupdate.go`
- **Size**: 528 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
// Copyright (C) 2019 G.J.R. Timmer <gjr.timmer@gmail.com>.
// Copyright (C) 2018 segment.com <friends@segment.com>
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build cgo
// +build cgo

package sqlite3

// SQLitePreUpdateData represents all of the data available during a
// pre-update hook call.
type SQLitePreUpdateData struct {
	Conn         *SQLiteConn
	Op           int
	DatabaseName string
	TableName    string
	OldRowID     int64
	NewRowID     int64
}

```



## Overview

Copyright (C) 2019 G.J.R. Timmer <gjr.timmer@gmail.com>.
Copyright (C) 2018 segment.com <friends@segment.com>

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build cgo
+build cgo
SQLitePreUpdateData represents all of the data available during a
pre-update hook call.

This file contains 21 lines of go code.

## Detailed Analysis

**Types**: SQLitePreUpdateData

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

