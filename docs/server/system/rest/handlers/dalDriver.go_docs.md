# dalDriver.go

## File Metadata
- **Path**: `server/system/rest/handlers/dalDriver.go`
- **Size**: 1,230 bytes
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
	DalDriverAPI interface {
		List(context.Context, *request.DalDriverList) (interface{}, error)
	}

	// HTTP API interface
	DalDriver struct {
		List func(http.ResponseWriter, *http.Request)
	}
)

func NewDalDriver(h DalDriverAPI) *DalDriver {
	return &DalDriver{
		List: func(w http.ResponseWriter, r *http.Request) {
			defer r.Body.Close()
			params := request.NewDalDriverList()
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

func (h DalDriver) MountRoutes(r chi.Router, middlewares ...func(http.Handler) http.Handler) {
	r.Group(func(r chi.Router) {
		r.Use(middlewares...)
		r.Get("/dal/drivers/", h.List)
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

**Functions**: NewDalDriver, MountRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

