# basicauth.go

## File Metadata
- **Path**: `server/vendor/github.com/99designs/basicauth-go/basicauth.go`
- **Size**: 1,015 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package basicauth

import (
	"fmt"
	"net/http"
)

// New returns a piece of middleware that will allow access only
// if the provided credentials match within the given service
// otherwise it will return a 401 and not call the next handler.
func New(realm string, credentials map[string][]string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			username, password, ok := r.BasicAuth()
			if !ok {
				unauthorized(w, realm)
				return
			}

			validPasswords, userFound := credentials[username]
			if !userFound {
				unauthorized(w, realm)
				return
			}

			for _, validPassword := range validPasswords {
				if password == validPassword {
					next.ServeHTTP(w, r)
					return
				}
			}

			unauthorized(w, realm)
		})
	}
}

func unauthorized(w http.ResponseWriter, realm string) {
	w.Header().Add("WWW-Authenticate", fmt.Sprintf(`Basic realm="%s"`, realm))
	w.WriteHeader(http.StatusUnauthorized)
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: New, unauthorized

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

