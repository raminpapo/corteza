# router.go

## File Metadata
- **Path**: `server/pkg/websocket/router.go`
- **Size**: 379 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package websocket

import (
	"github.com/go-chi/chi/v5"
)

// MountRoutes initialize route for websocket
// No middleware used, since anyone can open connection and
// send first message with valid JWT token,
// If it's valid then we keep the connection open or close it
func (ws *server) MountRoutes(r chi.Router) {
	// Initialize handlers & controllers.
	r.Get("/", ws.Open)
}

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

