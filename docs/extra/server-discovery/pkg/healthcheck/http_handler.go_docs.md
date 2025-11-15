# http_handler.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/healthcheck/http_handler.go`
- **Size**: 322 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package healthcheck

import "net/http"

func HttpHandler() http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		results := Defaults().Run(r.Context())
		if results.Healthy() {
			w.WriteHeader(http.StatusOK)
		} else {
			w.WriteHeader(http.StatusInternalServerError)
		}

		results.WriteTo(w)
	}
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: HttpHandler

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

