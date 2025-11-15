# sqlite3_opt_serialize_omit.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_serialize_omit.go`
- **Size**: 555 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
//go:build libsqlite3 && !sqlite_serialize
// +build libsqlite3,!sqlite_serialize

package sqlite3

import (
	"errors"
)

/*
#cgo CFLAGS: -DSQLITE_OMIT_DESERIALIZE
*/
import "C"

func (c *SQLiteConn) Serialize(schema string) ([]byte, error) {
	return nil, errors.New("sqlite3: Serialize requires the sqlite_serialize build tag when using the libsqlite3 build tag")
}

func (c *SQLiteConn) Deserialize(b []byte, schema string) error {
	return errors.New("sqlite3: Deserialize requires the sqlite_serialize build tag when using the libsqlite3 build tag")
}

```



## Overview

go:build libsqlite3 && !sqlite_serialize
+build libsqlite3,!sqlite_serialize

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: Serialize, Deserialize

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

