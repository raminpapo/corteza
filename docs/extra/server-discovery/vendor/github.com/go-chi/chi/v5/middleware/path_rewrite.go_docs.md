# path_rewrite.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-chi/chi/v5/middleware/path_rewrite.go`
- **Size**: 422 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package middleware

import (
	"net/http"
	"strings"
)

// PathRewrite is a simple middleware which allows you to rewrite the request URL path.
func PathRewrite(old, new string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			r.URL.Path = strings.Replace(r.URL.Path, old, new, 1)
			next.ServeHTTP(w, r)
		})
	}
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: PathRewrite

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

