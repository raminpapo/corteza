# conn_go19.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/conn_go19.go`
- **Size**: 472 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// +build go1.9

package sqlmw

import "database/sql/driver"

var (
	_ driver.NamedValueChecker = wrappedConn{}
)

func defaultCheckNamedValue(nv *driver.NamedValue) (err error) {
	nv.Value, err = driver.DefaultParameterConverter.ConvertValue(nv.Value)
	return err
}

func (c wrappedConn) CheckNamedValue(v *driver.NamedValue) error {
	if checker, ok := c.parent.(driver.NamedValueChecker); ok {
		return checker.CheckNamedValue(v)
	}

	return defaultCheckNamedValue(v)
}

```



## Overview

+build go1.9

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: defaultCheckNamedValue, CheckNamedValue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

