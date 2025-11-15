# middleware.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-chi/chi/v5/middleware/middleware.go`
- **Size**: 684 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package middleware

import "net/http"

// New will create a new middleware handler from a http.Handler.
func New(h http.Handler) func(next http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			h.ServeHTTP(w, r)
		})
	}
}

// contextKey is a value for use with context.WithValue. It's used as
// a pointer so it fits in an interface{} without allocation. This technique
// for defining context keys was copied from Go 1.7's new use of context in net/http.
type contextKey struct {
	name string
}

func (k *contextKey) String() string {
	return "chi/middleware context value " + k.name
}

```



## Overview

New will create a new middleware handler from a http.Handler.

This file contains 23 lines of go code.

## Detailed Analysis

**Types**: contextKey

**Functions**: New, String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

