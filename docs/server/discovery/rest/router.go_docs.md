# router.go

## File Metadata
- **Path**: `server/discovery/rest/router.go`
- **Size**: 481 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package rest

import (
	"github.com/go-chi/chi/v5"

	"github.com/cortezaproject/corteza/server/discovery/rest/handlers"
	"github.com/cortezaproject/corteza/server/pkg/auth"
)

func MountRoutes() func(r chi.Router) {
	return func(r chi.Router) {
		r.Group(func(r chi.Router) {
			r.Use(auth.HttpTokenValidator("discovery"))

			handlers.NewResources(Resources()).MountRoutes(r)
			handlers.NewFeed(Feed()).MountRoutes(r)
			handlers.NewMappings(Mappings()).MountRoutes(r)
		})
	}
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

