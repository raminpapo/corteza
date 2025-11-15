# mssql_go110pre.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/mssql_go110pre.go`
- **Size**: 565 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
// +build !go1.10

package mssql

import (
	"database/sql/driver"
	"errors"
)

func (r *Result) LastInsertId() (int64, error) {
	s, err := r.c.Prepare("select cast(@@identity as bigint)")
	if err != nil {
		return 0, err
	}
	defer s.Close()
	rows, err := s.Query(nil)
	if err != nil {
		return 0, err
	}
	defer rows.Close()
	dest := make([]driver.Value, 1)
	err = rows.Next(dest)
	if err != nil {
		return 0, err
	}
	if dest[0] == nil {
		return -1, errors.New("There is no generated identity value")
	}
	lastInsertId := dest[0].(int64)
	return lastInsertId, nil
}

```



## Overview

+build !go1.10

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: LastInsertId

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

