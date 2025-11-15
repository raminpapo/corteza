# truncate_clauses.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exp/truncate_clauses.go`
- **Size**: 1,031 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package exp

type (
	TruncateClauses interface {
		HasTable() bool
		clone() *truncateClauses

		Table() ColumnListExpression
		SetTable(tables ColumnListExpression) TruncateClauses

		Options() TruncateOptions
		SetOptions(opts TruncateOptions) TruncateClauses
	}
	truncateClauses struct {
		tables  ColumnListExpression
		options TruncateOptions
	}
)

func NewTruncateClauses() TruncateClauses {
	return &truncateClauses{}
}

func (tc *truncateClauses) HasTable() bool {
	return tc.tables != nil
}

func (tc *truncateClauses) clone() *truncateClauses {
	return &truncateClauses{
		tables: tc.tables,
	}
}

func (tc *truncateClauses) Table() ColumnListExpression {
	return tc.tables
}
func (tc *truncateClauses) SetTable(tables ColumnListExpression) TruncateClauses {
	ret := tc.clone()
	ret.tables = tables
	return ret
}

func (tc *truncateClauses) Options() TruncateOptions {
	return tc.options
}
func (tc *truncateClauses) SetOptions(opts TruncateOptions) TruncateClauses {
	ret := tc.clone()
	ret.options = opts
	return ret
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: NewTruncateClauses, HasTable, clone, Table, SetTable, Options, SetOptions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

