# cors.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/api/server/cors.go`
- **Size**: 645 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package server

import (
	"net/http"

	"github.com/go-chi/cors"
)

// Sets up default CORS rules to use as a middleware
func handleCORS(next http.Handler) http.Handler {
	return cors.New(cors.Options{
		AllowedOrigins: []string{
			"http://*",
			"https://*",
		},
		AllowedMethods: []string{
			http.MethodHead,
			http.MethodGet,
			http.MethodPost,
			http.MethodPut,
			http.MethodPatch,
			http.MethodDelete,
		},
		AllowedHeaders: []string{
			"Accept",
			"Authorization",
			"Content-Type",
			"X-CSRF-ID",
		},
		AllowCredentials: true,
		MaxAge:           300, // Maximum value not ignored by any of major browsers
	}).Handler(next)
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: handleCORS

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

