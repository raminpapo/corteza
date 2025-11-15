# debug.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/api/debug.go`
- **Size**: 613 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package api

import (
	"context"
	"net/http"
)

// Debug context
type ctxKeyDebug struct{}

// Packs remote address to context
func DebugToContext(production bool) func(next http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
			next.ServeHTTP(w, req.WithContext(context.WithValue(req.Context(), ctxKeyDebug{}, !production)))
		})
	}
}

// DebugFromContext returns remote IP address from context
func DebugFromContext(ctx context.Context) bool {
	debug, ok := ctx.Value(ctxKeyDebug{}).(bool)
	return ok && debug
}

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Types**: ctxKeyDebug

**Functions**: DebugToContext, DebugFromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

