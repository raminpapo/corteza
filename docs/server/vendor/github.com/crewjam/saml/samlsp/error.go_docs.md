# error.go

## File Metadata
- **Path**: `server/vendor/github.com/crewjam/saml/samlsp/error.go`
- **Size**: 799 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package samlsp

import (
	"log"
	"net/http"

	"github.com/crewjam/saml"
)

// ErrorFunction is a callback that is invoked to return an error to the
// web user.
type ErrorFunction func(w http.ResponseWriter, r *http.Request, err error)

// DefaultOnError is the default ErrorFunction implementation. It prints
// an message via the standard log package and returns a simple text
// "Forbidden" message to the user.
func DefaultOnError(w http.ResponseWriter, _ *http.Request, err error) {
	if parseErr, ok := err.(*saml.InvalidResponseError); ok {
		log.Printf("WARNING: received invalid saml response: %s (now: %s) %s",
			parseErr.Response, parseErr.Now, parseErr.PrivateErr)
	} else {
		log.Printf("ERROR: %s", err)
	}
	http.Error(w, http.StatusText(http.StatusForbidden), http.StatusForbidden)
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: ErrorFunction

**Functions**: DefaultOnError

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

