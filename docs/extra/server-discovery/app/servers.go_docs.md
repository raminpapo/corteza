# servers.go

## File Metadata
- **Path**: `extra/server-discovery/app/servers.go`
- **Size**: 739 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package app

import (
	searcherRest "github.com/cortezaproject/corteza/extra/server-discovery/searcher/rest"
	"github.com/cortezaproject/corteza/server/pkg/options"
	"github.com/go-chi/chi/v5"
	"go.uber.org/zap"
	"strings"
)

func (app *CortezaDiscoveryApp) MountHttpRoutes(r chi.Router) {
	var (
		ho = app.Opt.HTTPServer
	)

	func() {
		if !app.Opt.Searcher.Enabled {
			app.Log.Info("JSON REST API disabled")
			return
		}

		r.Route(options.CleanBase(ho.ApiBaseUrl), func(r chi.Router) {
			var fullPathAPI = "/" + strings.TrimPrefix(options.CleanBase(ho.BaseUrl, ho.ApiBaseUrl), "/")

			app.Log.Info(
				"JSON REST API enabled",
				zap.String("baseUrl", fullPathAPI),
			)

			r.Route("/", searcherRest.MountRoutes())
		})
	}()

}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: MountHttpRoutes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

