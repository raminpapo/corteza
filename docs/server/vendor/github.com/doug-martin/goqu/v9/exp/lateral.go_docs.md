# lateral.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/lateral.go`
- **Size**: 583 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package exp

type (
	lateral struct {
		table AppendableExpression
	}
)

// Creates a new SQL lateral expression
//   L(From("test")) -> LATERAL (SELECT * FROM "tests")
func NewLateralExpression(table AppendableExpression) LateralExpression {
	return lateral{table: table}
}

func (l lateral) Clone() Expression {
	return NewLateralExpression(l.table)
}

func (l lateral) Table() AppendableExpression {
	return l.table
}

func (l lateral) Expression() Expression               { return l }
func (l lateral) As(val interface{}) AliasedExpression { return NewAliasExpression(l, val) }

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: NewLateralExpression, Clone, Table, Expression, As

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

