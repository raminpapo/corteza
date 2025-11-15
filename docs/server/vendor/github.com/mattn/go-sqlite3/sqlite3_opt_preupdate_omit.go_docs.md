# sqlite3_opt_preupdate_omit.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_preupdate_omit.go`
- **Size**: 811 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// Copyright (C) 2019 G.J.R. Timmer <gjr.timmer@gmail.com>.
// Copyright (C) 2018 segment.com <friends@segment.com>
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build !sqlite_preupdate_hook && cgo
// +build !sqlite_preupdate_hook,cgo

package sqlite3

// RegisterPreUpdateHook sets the pre-update hook for a connection.
//
// The callback is passed a SQLitePreUpdateData struct with the data for
// the update, as well as methods for fetching copies of impacted data.
//
// If there is an existing preupdate hook for this connection, it will be
// removed. If callback is nil the existing hook (if any) will be removed
// without creating a new one.
func (c *SQLiteConn) RegisterPreUpdateHook(callback func(SQLitePreUpdateData)) {
	// NOOP
}

```



## Overview

Copyright (C) 2019 G.J.R. Timmer <gjr.timmer@gmail.com>.
Copyright (C) 2018 segment.com <friends@segment.com>

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build !sqlite_preupdate_hook && cgo
+build !sqlite_preupdate_hook,cgo
RegisterPreUpdateHook sets the pre-update hook for a connection.

The callback is passed a SQLitePreUpdateData struct with the data for
the update, as well as methods for fetching copies of impacted data.

If there is an existing preupdate hook for this connection, it will be
removed. If callback is nil the existing hook (if any) will be removed
without creating a new one.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: RegisterPreUpdateHook

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

