# custom_labels.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/custom_labels.go`
- **Size**: 437 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package rdbms

import (
	"context"

	"github.com/doug-martin/goqu/v9"
)

func (s Store) DeleteExtraLabels(ctx context.Context, kind string, resourceId uint64, name ...string) error {
	var (
		expr = []goqu.Expression{
			goqu.C("kind").Eq(kind),
			goqu.C("rel_resource").Eq(resourceId),
		}
	)

	if len(name) > 0 {
		expr = append(expr, goqu.C("name").NotIn(name))
	}

	return s.Exec(ctx, labelDeleteQuery(s.Dialect.GOQU(), expr...))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: DeleteExtraLabels

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

