# cookie_go111.go

## File Metadata
- **Path**: `server/vendor/github.com/gorilla/sessions/cookie_go111.go`
- **Size**: 438 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// +build go1.11

package sessions

import "net/http"

// newCookieFromOptions returns an http.Cookie with the options set.
func newCookieFromOptions(name, value string, options *Options) *http.Cookie {
	return &http.Cookie{
		Name:     name,
		Value:    value,
		Path:     options.Path,
		Domain:   options.Domain,
		MaxAge:   options.MaxAge,
		Secure:   options.Secure,
		HttpOnly: options.HttpOnly,
		SameSite: options.SameSite,
	}

}

```



## Overview

+build go1.11
newCookieFromOptions returns an http.Cookie with the options set.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: newCookieFromOptions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

