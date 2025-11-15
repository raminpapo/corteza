# closenotify18.go

## File Metadata
- **Path**: `server/vendor/github.com/go-chi/chi/middleware/closenotify18.go`
- **Size**: 488 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// +build go1.8 appengine

package middleware

import (
	"net/http"
)

// CloseNotify is a middleware that cancels ctx when the underlying
// connection has gone away. It can be used to cancel long operations
// on the server when the client disconnects before the response is ready.
//
// Note: this behaviour is standard in Go 1.8+, so the middleware does nothing
// on 1.8+ and exists just for backwards compatibility.
func CloseNotify(next http.Handler) http.Handler {
	return next
}

```



## Overview

+build go1.8 appengine

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: CloseNotify

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

