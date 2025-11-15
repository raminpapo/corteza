# custom_metrics_test.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/custom_metrics_test.go`
- **Size**: 985 bytes
- **Language**: go
- **Lines**: 37

## Source Code

```go
package rdbms

import (
	"strings"
	"testing"

	"github.com/doug-martin/goqu/v9"
	"github.com/stretchr/testify/require"
)

func Test_timestampStats(t *testing.T) {
	tests := []struct {
		fields []string
		sql    string
	}{
		{
			fields: []string{"a"},
			sql:    `SELECT COUNT(*), SUM(CASE  WHEN ("a_at" IS NOT NULL) THEN 1 ELSE 0 END) AS "a", SUM(CASE  WHEN ("a_at" IS NULL) THEN 1 ELSE 0 END) AS "valid"`,
		},
		{
			fields: []string{"a", "b"},
			sql:    `SELECT COUNT(*), SUM(CASE  WHEN ("a_at" IS NOT NULL) THEN 1 ELSE 0 END) AS "a", SUM(CASE  WHEN ("b_at" IS NOT NULL) THEN 1 ELSE 0 END) AS "b", SUM(CASE  WHEN (("a_at" IS NULL) AND ("b_at" IS NULL)) THEN 1 ELSE 0 END) AS "valid"`,
		},
	}
	for _, tt := range tests {
		t.Run(strings.Join(tt.fields, "+"), func(t *testing.T) {
			var (
				req         = require.New(t)
				ee          = timestampStatExpr(tt.fields...)
				sql, _, err = goqu.Select(ee...).ToSQL()
			)

			req.NoError(err)
			req.Equal(tt.sql, sql)
		})
	}
}

```



## Overview

This is a go file.

This file contains 37 lines of go code.

## Detailed Analysis

**Functions**: Test_timestampStats

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

