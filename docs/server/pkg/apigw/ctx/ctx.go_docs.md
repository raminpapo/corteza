# ctx.go

## File Metadata
- **Path**: `server/pkg/apigw/ctx/ctx.go`
- **Size**: 801 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package ctx

import (
	"context"

	"github.com/cortezaproject/corteza/server/pkg/apigw/profiler"
	"github.com/cortezaproject/corteza/server/pkg/apigw/types"
)

type (
	scopeCtxKey    struct{}
	profilerCtxKey struct{}
)

func ScopeToContext(ctx context.Context, s *types.Scp) context.Context {
	return context.WithValue(ctx, scopeCtxKey{}, s)
}

func ScopeFromContext(ctx context.Context) (ss *types.Scp) {
	s := ctx.Value(scopeCtxKey{})

	if s == nil {
		return &types.Scp{}
	}

	return s.(*types.Scp)
}

func ProfilerToContext(ctx context.Context, h interface{}) context.Context {
	return context.WithValue(ctx, profilerCtxKey{}, h)
}

func ProfilerFromContext(ctx context.Context) (h *profiler.Hit) {
	hh := ctx.Value(profilerCtxKey{})

	if hh == nil {
		return nil
	}

	return hh.(*profiler.Hit)
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: ScopeToContext, ScopeFromContext, ProfilerToContext, ProfilerFromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

