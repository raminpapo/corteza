# query_factory.go

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/exec/query_factory.go`
- **Size**: 933 bytes
- **Language**: go
- **Lines**: 36

## Source Code

```go
package exec

import (
	"context"
	"database/sql"

	"github.com/doug-martin/goqu/v9/internal/sb"
)

type (
	// nolint:stylecheck // keep name for backwards compatibility
	DbExecutor interface {
		ExecContext(ctx context.Context, query string, args ...interface{}) (sql.Result, error)
		QueryContext(ctx context.Context, query string, args ...interface{}) (*sql.Rows, error)
	}
	QueryFactory interface {
		FromSQL(sql string, args ...interface{}) QueryExecutor
		FromSQLBuilder(b sb.SQLBuilder) QueryExecutor
	}
	querySupport struct {
		de DbExecutor
	}
)

func NewQueryFactory(de DbExecutor) QueryFactory {
	return &querySupport{de}
}

func (qs *querySupport) FromSQL(query string, args ...interface{}) QueryExecutor {
	return newQueryExecutor(qs.de, nil, query, args...)
}

func (qs *querySupport) FromSQLBuilder(b sb.SQLBuilder) QueryExecutor {
	query, args, err := b.ToSQL()
	return newQueryExecutor(qs.de, err, query, args...)
}

```



## Overview

This is a go file.

This file contains 36 lines of go code.

## Detailed Analysis

**Functions**: NewQueryFactory, FromSQL, FromSQLBuilder

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

