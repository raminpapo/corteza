# setup.go

## File Metadata
- **Path**: `server/tests/dal/setup/postgres/setup.go`
- **Size**: 502 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package postgres

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/logger"
	"github.com/cortezaproject/corteza/server/store/adapters/rdbms"
	"github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers/postgres"
	"github.com/jmoiron/sqlx"
)

func Setup(ctx context.Context, dsn string) (_ *sqlx.DB, err error) {
	var (
		cfg *rdbms.ConnConfig
	)

	cfg, err = postgres.NewConfig(dsn)
	if err != nil {
		return
	}

	return rdbms.Connect(ctx, logger.MakeDebugLogger(), cfg)
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Setup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

