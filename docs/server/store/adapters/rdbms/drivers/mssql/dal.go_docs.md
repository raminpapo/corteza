# dal.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/drivers/mssql/dal.go`
- **Size**: 693 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package mssql

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/dal"
	rdbmsdal "github.com/cortezaproject/corteza/server/store/adapters/rdbms/dal"
)

func init() {
	// dal.RegisterConnector(dalConnector, SCHEMA, debugSchema)
	dal.RegisterConnector(dalConnector, SCHEMA)
}

func dalConnector(ctx context.Context, dsn string) (_ dal.Connection, err error) {
	cfg, err := NewConfig(dsn)
	if err != nil {
		return
	}

	// @todo rework the config building a bit; this will do for now
	if cfg.ConnTryMax >= 99 {
		cfg.ConnTryMax = 2
	}

	db, err := connectBase(ctx, cfg)

	if err != nil {
		return
	}
	return rdbmsdal.Connection(db, Dialect(), DataDefiner(cfg.DBName, db)), nil
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: init, dalConnector

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

