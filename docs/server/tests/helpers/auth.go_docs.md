# auth.go

## File Metadata
- **Path**: `server/tests/helpers/auth.go`
- **Size**: 429 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package helpers

import (
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/steinfletcher/apitest"

	"github.com/cortezaproject/corteza/server/pkg/auth"
)

func BindAuthMiddleware(r chi.Router) {
	r.Use(
		auth.HttpTokenVerifier,
		auth.HttpTokenValidator(),
	)
}

func ReqHeaderRawAuthBearer(token []byte) apitest.Intercept {
	return func(req *http.Request) {
		req.Header.Set("Authorization", "Bearer "+string(token))
	}
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: BindAuthMiddleware, ReqHeaderRawAuthBearer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

