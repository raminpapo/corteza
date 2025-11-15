# mssql_go19pre.go

## File Metadata
- **Path**: `server/vendor/github.com/denisenkom/go-mssqldb/mssql_go19pre.go`
- **Size**: 418 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// +build !go1.9

package mssql

import (
	"database/sql/driver"
	"fmt"
)

func (s *Stmt) makeParamExtra(val driver.Value) (param, error) {
	return param{}, fmt.Errorf("mssql: unknown type for %T", val)
}

func scanIntoOut(name string, fromServer, scanInto interface{}) error {
	return fmt.Errorf("mssql: unsupported OUTPUT type, use a newer Go version")
}

func isOutputValue(val driver.Value) bool {
	return false
}

```



## Overview

+build !go1.9

This file contains 20 lines of go code.

## Detailed Analysis

**Types**: for

**Functions**: makeParamExtra, scanIntoOut, isOutputValue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

