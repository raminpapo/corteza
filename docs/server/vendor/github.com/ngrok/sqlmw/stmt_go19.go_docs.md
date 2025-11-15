# stmt_go19.go

## File Metadata
- **Path**: `server/vendor/github.com/ngrok/sqlmw/stmt_go19.go`
- **Size**: 403 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package sqlmw

import "database/sql/driver"

var _ driver.NamedValueChecker = wrappedStmt{}

func (s wrappedStmt) CheckNamedValue(v *driver.NamedValue) error {
	if checker, ok := s.parent.(driver.NamedValueChecker); ok {
		return checker.CheckNamedValue(v)
	}

	if checker, ok := s.conn.parent.(driver.NamedValueChecker); ok {
		return checker.CheckNamedValue(v)
	}

	return defaultCheckNamedValue(v)
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: CheckNamedValue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

