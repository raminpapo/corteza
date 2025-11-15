# options_go111.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/sessions/options_go111.go`
- **Size**: 561 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// +build go1.11

package sessions

import "net/http"

// Options stores configuration for a session or session store.
//
// Fields are a subset of http.Cookie fields.
type Options struct {
	Path   string
	Domain string
	// MaxAge=0 means no Max-Age attribute specified and the cookie will be
	// deleted after the browser session ends.
	// MaxAge<0 means delete cookie immediately.
	// MaxAge>0 means Max-Age attribute present and given in seconds.
	MaxAge   int
	Secure   bool
	HttpOnly bool
	// Defaults to http.SameSiteDefaultMode
	SameSite http.SameSite
}

```



## Overview

+build go1.11
Options stores configuration for a session or session store.

Fields are a subset of http.Cookie fields.

This file contains 22 lines of go code.

## Detailed Analysis

**Types**: Options

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

