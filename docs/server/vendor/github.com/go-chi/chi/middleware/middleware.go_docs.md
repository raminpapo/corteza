# middleware.go

## File Metadata
- **Path**: `server/vendor/github.com/go-chi/chi/middleware/middleware.go`
- **Size**: 384 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package middleware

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

contextKey is a value for use with context.WithValue. It's used as
a pointer so it fits in an interface{} without allocation. This technique
for defining context keys was copied from Go 1.7's new use of context in net/http.

This file contains 12 lines of go code.

## Detailed Analysis

**Types**: contextKey

**Functions**: String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

