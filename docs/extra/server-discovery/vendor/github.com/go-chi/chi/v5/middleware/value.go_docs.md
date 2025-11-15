# value.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-chi/chi/v5/middleware/value.go`
- **Size**: 436 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package middleware

import (
	"context"
	"net/http"
)

// WithValue is a middleware that sets a given key/value in a context chain.
func WithValue(key, val interface{}) func(next http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		fn := func(w http.ResponseWriter, r *http.Request) {
			r = r.WithContext(context.WithValue(r.Context(), key, val))
			next.ServeHTTP(w, r)
		}
		return http.HandlerFunc(fn)
	}
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: WithValue

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

