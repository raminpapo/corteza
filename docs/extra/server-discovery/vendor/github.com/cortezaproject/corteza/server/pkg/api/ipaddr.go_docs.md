# ipaddr.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/api/ipaddr.go`
- **Size**: 733 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package api

import (
	"context"
	"net/http"
)

// Key to use when setting the request ID.
type ctxKeyRemoteAddr int

// RemoteAddrKey is the key that holds th unique request ID in a request context.
const remoteAddrKey ctxKeyRemoteAddr = 0

// Packs remote address to context
func RemoteAddrToContext(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
		next.ServeHTTP(w, req.WithContext(context.WithValue(req.Context(), remoteAddrKey, req.RemoteAddr)))
	})
}

// RemoteAddrFromContext returns remote IP address from context
func RemoteAddrFromContext(ctx context.Context) string {
	v := ctx.Value(remoteAddrKey)
	if str, ok := v.(string); ok {
		return str
	}

	return ""
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Types**: ctxKeyRemoteAddr

**Functions**: RemoteAddrToContext, RemoteAddrFromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

