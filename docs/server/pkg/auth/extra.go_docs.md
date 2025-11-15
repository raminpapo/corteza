# extra.go

## File Metadata
- **Path**: `server/pkg/auth/extra.go`
- **Size**: 613 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package auth

import (
	"context"
	"net/http"
)

type (
	ExtraReqInfo struct {
		RemoteAddr string
		UserAgent  string
	}
)

func ExtraReqInfoMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), ExtraReqInfo{}, ExtraReqInfo{
			RemoteAddr: r.RemoteAddr,
			UserAgent:  r.UserAgent(),
		})))
	})
}

func GetExtraReqInfoFromContext(ctx context.Context) ExtraReqInfo {
	eti := ctx.Value(ExtraReqInfo{})
	if eti != nil {
		return eti.(ExtraReqInfo)
	} else {
		return ExtraReqInfo{}
	}
}

```



## Overview

This is a go file.

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: ExtraReqInfoMiddleware, GetExtraReqInfoFromContext

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

