# flags_test.go

## File Metadata
- **Path**: `server/store/tests/flags_test.go`
- **Size**: 1,099 bytes
- **Language**: go
- **Lines**: 53

## Source Code

```go
package tests

import (
	"context"
	"testing"

	"github.com/cortezaproject/corteza/server/pkg/flag/types"
	"github.com/cortezaproject/corteza/server/store"
	_ "github.com/joho/godotenv/autoload"
	"github.com/stretchr/testify/require"
)

func testFlags(t *testing.T, s store.Flags) {
	var (
		ctx = context.Background()
	)

	t.Run("create", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateFlags(ctx))
		req.NoError(s.CreateFlag(ctx, &types.Flag{
			Kind:       "kind",
			ResourceID: 1,
			OwnedBy:    2,
			Name:       "fname",
			Active:     true,
		}))
	})

	t.Run("update", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateFlags(ctx))
		req.NoError(s.UpdateFlag(ctx, &types.Flag{
			Kind:       "kind",
			ResourceID: 1,
			OwnedBy:    2,
			Name:       "fname",
			Active:     false,
		}))
	})

	t.Run("upsert", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateFlags(ctx))
		req.NoError(s.UpsertFlag(ctx, &types.Flag{
			Kind:       "kind",
			ResourceID: 1,
			OwnedBy:    2,
			Name:       "fname",
			Active:     true,
		}))
	})
}

```



## Overview

This is a go file.

This file contains 53 lines of go code.

## Detailed Analysis

**Functions**: testFlags

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

