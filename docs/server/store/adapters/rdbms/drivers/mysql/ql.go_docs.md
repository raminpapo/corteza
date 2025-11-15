# ql.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/mysql/ql.go`
- **Size**: 325 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package mysql

import (
	"github.com/cortezaproject/corteza/server/store/adapters/rdbms/ql"
	"github.com/doug-martin/goqu/v9/exp"
)

var (
	ref2exp = ql.ExprHandlerMap{
		"std": {
			Handler: func(args ...exp.Expression) exp.Expression {
				return exp.NewSQLFunctionExpression("STD", args[0])
			},
		},
	}.ExprHandlers()
)

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

