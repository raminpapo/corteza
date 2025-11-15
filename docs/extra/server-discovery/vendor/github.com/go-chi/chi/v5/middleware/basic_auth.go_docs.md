# basic_auth.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-chi/chi/v5/middleware/basic_auth.go`
- **Size**: 852 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package middleware

import (
	"crypto/subtle"
	"fmt"
	"net/http"
)

// BasicAuth implements a simple middleware handler for adding basic http auth to a route.
func BasicAuth(realm string, creds map[string]string) func(next http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			user, pass, ok := r.BasicAuth()
			if !ok {
				basicAuthFailed(w, realm)
				return
			}

			credPass, credUserOk := creds[user]
			if !credUserOk || subtle.ConstantTimeCompare([]byte(pass), []byte(credPass)) != 1 {
				basicAuthFailed(w, realm)
				return
			}

			next.ServeHTTP(w, r)
		})
	}
}

func basicAuthFailed(w http.ResponseWriter, realm string) {
	w.Header().Add("WWW-Authenticate", fmt.Sprintf(`Basic realm="%s"`, realm))
	w.WriteHeader(http.StatusUnauthorized)
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: BasicAuth, basicAuthFailed

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

