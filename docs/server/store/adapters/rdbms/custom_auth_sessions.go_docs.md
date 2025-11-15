# custom_auth_sessions.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/custom_auth_sessions.go`
- **Size**: 434 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package rdbms

import (
	"context"
	"time"

	"github.com/doug-martin/goqu/v9"
)

func (s Store) DeleteExpiredAuthSessions(ctx context.Context) error {
	return s.Exec(ctx, authSessionDeleteQuery(s.Dialect.GOQU(), goqu.C("expires_at").Lt(time.Now())))
}

func (s Store) DeleteAuthSessionsByUserID(ctx context.Context, userID uint64) error {
	return s.Exec(ctx, authSessionDeleteQuery(s.Dialect.GOQU(), goqu.C("rel_user").Eq(userID)))
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: DeleteExpiredAuthSessions, DeleteAuthSessionsByUserID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

