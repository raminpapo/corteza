# json.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/mssql/json.go`
- **Size**: 756 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package mssql

import (
	"fmt"
	"strconv"
	"strings"

	"github.com/doug-martin/goqu/v9/exp"
)

func jsonPathExpr(pp ...any) (exp.LiteralExpression, error) {
	if path, err := jsonPath(pp...); err != nil {
		return nil, err
	} else {
		return exp.NewLiteralExpression("'" + path + "'"), nil
	}
}

func jsonPath(pp ...any) (string, error) {
	var (
		sql strings.Builder
	)

	sql.WriteString(`$`)

	for _, p := range pp {
		switch path := p.(type) {
		case string:
			sql.WriteString(".")
			sql.WriteString(strings.ReplaceAll(path, "'", `\'`))
		case int:
			sql.WriteString("[")
			sql.WriteString(strconv.Itoa(path))
			sql.WriteString("]")
		default:
			return "", fmt.Errorf("unexpected path part (%q) type: %T", p, p)
		}
	}

	return sql.String(), nil
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: jsonPathExpr, jsonPath

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

