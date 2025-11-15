# token.go

## File Metadata
- **Path**: `server/auth/token.go`
- **Size**: 721 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package auth

import (
	"context"
	"github.com/cortezaproject/corteza/server/store"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	tokenService struct {
		store store.AuthOa2tokens
	}
)

func (svc tokenService) SearchByUserID(ctx context.Context, userID uint64) (types.AuthOa2tokenSet, error) {
	set, _, err := store.SearchAuthOa2tokens(ctx, svc.store, types.AuthOa2tokenFilter{UserID: userID})
	return set, err
}

func (svc tokenService) DeleteByID(ctx context.Context, ID uint64) error {
	return store.DeleteAuthOa2tokenByID(ctx, svc.store, ID)
}

func (svc tokenService) DeleteByUserID(ctx context.Context, userID uint64) error {
	return store.DeleteAuthOA2TokenByUserID(ctx, svc.store, userID)
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: SearchByUserID, DeleteByID, DeleteByUserID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

