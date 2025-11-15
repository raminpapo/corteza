# helpers_test.go

## File Metadata
- **Path**: `server/compose/service/helpers_test.go`
- **Size**: 956 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package service

import (
	"context"
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/store"
	sysTypes "github.com/cortezaproject/corteza/server/system/types"
	"github.com/stretchr/testify/require"
	"testing"
)

func resourceMaker(ctx context.Context, t *testing.T, s store.Storer, mods ...any) {
	req := require.New(t)

	for _, m := range mods {
		switch c := m.(type) {
		case *sysTypes.User:
			t.Log("creating User")
			req.NoError(store.CreateUser(ctx, s, c))

		case *sysTypes.Role:
			t.Log("creating Role")
			req.NoError(store.CreateRole(ctx, s, c))

		case *types.Namespace:
			t.Log("creating Namespace")
			req.NoError(store.CreateComposeNamespace(ctx, s, c))

		case *types.Module:
			t.Log("creating Module")
			req.NoError(store.CreateComposeModule(ctx, s, c))

		case *types.ModuleField:
			t.Log("creating ModuleField")
			req.NoError(store.CreateComposeModuleField(ctx, s, c))
		}
	}
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: resourceMaker

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

