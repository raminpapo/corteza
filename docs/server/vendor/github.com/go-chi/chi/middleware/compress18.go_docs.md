# compress18.go

## File Metadata
- **Path**: `server/vendor/github.com/go-chi/chi/middleware/compress18.go`
- **Size**: 324 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// +build go1.8 appengine

package middleware

import (
	"errors"
	"net/http"
)

func (w *maybeCompressResponseWriter) Push(target string, opts *http.PushOptions) error {
	if ps, ok := w.w.(http.Pusher); ok {
		return ps.Push(target, opts)
	}
	return errors.New("chi/middleware: http.Pusher is unavailable on the writer")
}

```



## Overview

+build go1.8 appengine

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: Push

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

