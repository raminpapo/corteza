# rbac_rules_test.go

## File Metadata
- **Path**: `server/store/tests/rbac_rules_test.go`
- **Size**: 1,525 bytes
- **Language**: go
- **Lines**: 57

## Source Code

```go
package tests

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/rbac"
	"github.com/cortezaproject/corteza/server/store"
	_ "github.com/joho/godotenv/autoload"
	"github.com/stretchr/testify/require"
	"testing"
)

func testRbacRules(t *testing.T, s store.RbacRules) {
	var (
		ctx = context.Background()
	)

	t.Run("create", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateRbacRules(ctx))
		req.NoError(s.CreateRbacRule(ctx, rbac.AllowRule(42, "res1", "op1")))
	})

	t.Run("update", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateRbacRules(ctx))
		req.NoError(s.UpdateRbacRule(ctx, rbac.AllowRule(42, "res1", "op1")))
	})

	t.Run("upsert", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateRbacRules(ctx))
		req.NoError(s.UpsertRbacRule(ctx, rbac.AllowRule(42, "res1", "op1")))
		set, _, err := s.SearchRbacRules(ctx, rbac.RuleFilter{})
		req.NoError(err)
		req.Len(set, 1)
		req.True(set[0].Access == rbac.Allow)

		req.NoError(s.UpsertRbacRule(ctx, rbac.DenyRule(42, "res1", "op1")))
		set, _, err = s.SearchRbacRules(ctx, rbac.RuleFilter{})
		req.NoError(err)
		req.Len(set, 1)
		req.True(set[0].Access == rbac.Deny)
	})

	t.Run("search", func(t *testing.T) {
		req := require.New(t)
		req.NoError(s.TruncateRbacRules(ctx))
		req.NoError(s.CreateRbacRule(ctx,
			rbac.AllowRule(42, "res1", "op1"),
			rbac.AllowRule(42, "res2", "op2"),
		))

		set, _, err := s.SearchRbacRules(ctx, rbac.RuleFilter{})
		req.NoError(err)
		req.Len(set, 2)
	})
}

```



## Overview

This is a go file.

This file contains 57 lines of go code.

## Detailed Analysis

**Functions**: testRbacRules

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

