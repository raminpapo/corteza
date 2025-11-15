# recoverer.go

## File Metadata
- **Path**: `server/vendor/github.com/go-chi/chi/middleware/recoverer.go`
- **Size**: 1,006 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package middleware

// The original work was derived from Goji's middleware, source:
// https://github.com/zenazn/goji/tree/master/web/middleware

import (
	"fmt"
	"net/http"
	"os"
	"runtime/debug"
)

// Recoverer is a middleware that recovers from panics, logs the panic (and a
// backtrace), and returns a HTTP 500 (Internal Server Error) status if
// possible. Recoverer prints a request ID if one is provided.
//
// Alternatively, look at https://github.com/pressly/lg middleware pkgs.
func Recoverer(next http.Handler) http.Handler {
	fn := func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if rvr := recover(); rvr != nil {

				logEntry := GetLogEntry(r)
				if logEntry != nil {
					logEntry.Panic(rvr, debug.Stack())
				} else {
					fmt.Fprintf(os.Stderr, "Panic: %+v\n", rvr)
					debug.PrintStack()
				}

				http.Error(w, http.StatusText(http.StatusInternalServerError), http.StatusInternalServerError)
			}
		}()

		next.ServeHTTP(w, r)
	}

	return http.HandlerFunc(fn)
}

```



## Overview

The original work was derived from Goji's middleware, source:
https://github.com/zenazn/goji/tree/master/web/middleware

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: Recoverer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

