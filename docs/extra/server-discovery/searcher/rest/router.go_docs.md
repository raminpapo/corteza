# router.go

## File Metadata
- **Path**: `extra/server-discovery/searcher/rest/router.go`
- **Size**: 410 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package rest

import (
	"github.com/cortezaproject/corteza/extra/server-discovery/pkg/auth"
	"github.com/cortezaproject/corteza/extra/server-discovery/searcher/rest/handlers"
	"github.com/go-chi/chi/v5"
)

func MountRoutes() func(r chi.Router) {
	return func(r chi.Router) {
		r.Group(func(r chi.Router) {
			r.Use(auth.HttpTokenValidator("discovery"))
			handlers.NewSearch(Search()).MountRoutes(r)
		})
	}
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

