# goqu.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/ddl/goqu.go`
- **Size**: 528 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package ddl

import "github.com/doug-martin/goqu/v9/exp"

// goqu's little helpers

type (
	// literalExpression is a wrapper around goqu's LiteralExpression
	sqlExpression struct {
		exp.LiteralExpression
	}
)

func SQLExpression(e exp.LiteralExpression) exp.SQLExpression {
	return &sqlExpression{e}
}

func (e *sqlExpression) ToSQL() (string, []any, error) { return e.Literal(), e.Args(), nil }
func (e *sqlExpression) IsPrepared() bool              { return e.IsPrepared() }

var (
	_ exp.SQLExpression = &sqlExpression{}
)

```



## Overview

goqu's little helpers

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: SQLExpression, ToSQL, IsPrepared

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

