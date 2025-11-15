# handler.go

## File Metadata
- **Path**: `server/pkg/apigw/profiler/handler.go`
- **Size**: 379 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package profiler

import "net/http"

func StartHandler(next http.Handler) http.Handler {
	return http.HandlerFunc(func(rw http.ResponseWriter, r *http.Request) {
		// add some info to context
		next.ServeHTTP(rw, r)
	})
}

func FinishHandler(next http.Handler) http.Handler {
	return http.HandlerFunc(func(rw http.ResponseWriter, r *http.Request) {
		next.ServeHTTP(rw, r)
	})
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: StartHandler, FinishHandler

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

