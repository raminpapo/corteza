# actionlog.go

## File Metadata
- **Path**: `server/system/rest/handlers/actionlog.go`
- **Size**: 1,228 bytes
- **Language**: go
- **Lines**: 57

## Source Code

```go
package handlers

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//
// Definitions file that controls how this file is generated:
//

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/api"
	"github.com/cortezaproject/corteza/server/system/rest/request"
	"github.com/go-chi/chi/v5"
	"net/http"
)

type (
	// Internal API interface
	ActionlogAPI interface {
		List(context.Context, *request.ActionlogList) (interface{}, error)
	}

	// HTTP API interface
	Actionlog struct {
		List func(http.ResponseWriter, *http.Request)
	}
)

func NewActionlog(h ActionlogAPI) *Actionlog {
	return &Actionlog{
		List: func(w http.ResponseWriter, r *http.Request) {
			defer r.Body.Close()
			params := request.NewActionlogList()
			if err := params.Fill(r); err != nil {
				api.Send(w, r, err)
				return
			}

			value, err := h.List(r.Context(), params)
			if err != nil {
				api.Send(w, r, err)
				return
			}

			api.Send(w, r, value)
		},
	}
}

func (h Actionlog) MountRoutes(r chi.Router, middlewares ...func(http.Handler) http.Handler) {
	r.Group(func(r chi.Router) {
		r.Use(middlewares...)
		r.Get("/actionlog/", h.List)
	})
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

Definitions file that controls how this file is generated:


This file contains 57 lines of go code.

## Detailed Analysis

**Functions**: NewActionlog, MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

