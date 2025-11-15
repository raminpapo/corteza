# handler.go

## File Metadata
- **Path**: `server/vendor/github.com/crewjam/httperr/handler.go`
- **Size**: 558 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package httperr

import "net/http"

// The HandlerFunc type is an adapter to allow the use of
// ordinary functions as HTTP handlers.  If f is a function
// with the appropriate signature, HandlerFunc(f) is a
// Handler object that calls f.
type HandlerFunc func(http.ResponseWriter, *http.Request) error

// ServeHTTP calls f(w, r).
func (f HandlerFunc) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	if err := f(w, r); err != nil {
		if v := r.Context().Value(onErrorIndex); v != nil {
			v.(func(error))(err)
		} else {
			Write(w, r, err)
		}
	}
}

```



## Overview

The HandlerFunc type is an adapter to allow the use of
ordinary functions as HTTP handlers.  If f is a function
with the appropriate signature, HandlerFunc(f) is a
Handler object that calls f.

This file contains 20 lines of go code.

## Detailed Analysis

**Types**: is, HandlerFunc

**Functions**: ServeHTTP

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

