# router.go

## File Metadata
- **Path**: `server/federation/rest/router.go`
- **Size**: 782 bytes
- **Language**: go
- **Lines**: 29

## Source Code

```go
package rest

import (
	"github.com/go-chi/chi/v5"

	"github.com/cortezaproject/corteza/server/federation/rest/handlers"
	"github.com/cortezaproject/corteza/server/pkg/auth"
)

func MountRoutes() func(r chi.Router) {
	return func(r chi.Router) {
		r.Group(func(r chi.Router) {
			handlers.NewNodeHandshake(NodeHandshake{}.New()).MountRoutes(r)
		})

		// Protect all _private_ routes
		r.Group(func(r chi.Router) {
			r.Use(auth.HttpTokenValidator("api"))

			handlers.NewPermissions(Permissions{}.New()).MountRoutes(r)

			handlers.NewNode(Node{}.New()).MountRoutes(r)
			handlers.NewManageStructure((ManageStructure{}.New())).MountRoutes(r)

			handlers.NewSyncData((SyncData{}.New())).MountRoutes(r)
			handlers.NewSyncStructure((SyncStructure{}.New())).MountRoutes(r)
		})
	}
}

```



## Overview

This is a go file.

This file contains 29 lines of go code.

## Detailed Analysis

**Functions**: MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

