# custom_rbac.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/custom_rbac.go`
- **Size**: 327 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package rdbms

import (
	"context"

	"github.com/doug-martin/goqu/v9"
)

func (s Store) TransferRbacRules(ctx context.Context, src, dst uint64) (err error) {
	var (
		transfer = s.Dialect.GOQU().Update(rbacRuleTable).
			Set(goqu.Record{"rel_role": dst}).
			Where(goqu.Ex{"rel_role": src})
	)

	return s.Exec(ctx, transfer)
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: TransferRbacRules

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

