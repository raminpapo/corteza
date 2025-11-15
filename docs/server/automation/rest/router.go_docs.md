# router.go

## File Metadata
- **Path**: `server/automation/rest/router.go`
- **Size**: 760 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package rest

import (
	"github.com/go-chi/chi/v5"

	"github.com/cortezaproject/corteza/server/automation/rest/handlers"
	"github.com/cortezaproject/corteza/server/pkg/auth"
)

func MountRoutes() func(r chi.Router) {
	return func(r chi.Router) {
		// Protect all _private_ routes
		r.Group(func(r chi.Router) {
			r.Use(auth.HttpTokenValidator("api"))

			handlers.NewWorkflow(Workflow{}.New()).MountRoutes(r)
			handlers.NewTrigger(Trigger{}.New()).MountRoutes(r)
			handlers.NewSession(Session{}.New()).MountRoutes(r)
			handlers.NewFunction(Function{}.New()).MountRoutes(r)
			handlers.NewType(Type{}.New()).MountRoutes(r)
			handlers.NewPermissions(Permissions{}.New()).MountRoutes(r)
			handlers.NewEventTypes(EventTypes{}.New()).MountRoutes(r)
		})
	}
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

