# sqlite3_opt_column_metadata.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_column_metadata.go`
- **Size**: 529 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
//go:build sqlite_column_metadata
// +build sqlite_column_metadata

package sqlite3

/*
#ifndef USE_LIBSQLITE3
#cgo CFLAGS: -DSQLITE_ENABLE_COLUMN_METADATA
#include <sqlite3-binding.h>
#else
#include <sqlite3.h>
#endif
*/
import "C"

// ColumnTableName returns the table that is the origin of a particular result
// column in a SELECT statement.
//
// See https://www.sqlite.org/c3ref/column_database_name.html
func (s *SQLiteStmt) ColumnTableName(n int) string {
	return C.GoString(C.sqlite3_column_table_name(s.s, C.int(n)))
}

```



## Overview

go:build sqlite_column_metadata
+build sqlite_column_metadata

ifndef USE_LIBSQLITE3
cgo CFLAGS: -DSQLITE_ENABLE_COLUMN_METADATA
include <sqlite3-binding.h>
else
include <sqlite3.h>
endif

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: ColumnTableName

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

