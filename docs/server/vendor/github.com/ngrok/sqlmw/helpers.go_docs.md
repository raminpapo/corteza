# helpers.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/helpers.go`
- **Size**: 455 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package sqlmw

import (
	"database/sql/driver"
	"errors"
)

// namedValueToValue is a helper function copied from the database/sql package
func namedValueToValue(named []driver.NamedValue) ([]driver.Value, error) {
	dargs := make([]driver.Value, len(named))
	for n, param := range named {
		if len(param.Name) > 0 {
			return nil, errors.New("sql: driver does not support the use of Named Parameters")
		}
		dargs[n] = param.Value
	}
	return dargs, nil
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: namedValueToValue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

