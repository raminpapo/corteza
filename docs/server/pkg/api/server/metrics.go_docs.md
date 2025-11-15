# metrics.go

## File Metadata
- **Path**: `server/pkg/api/server/metrics.go`
- **Size**: 623 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package server

import (
	"github.com/99designs/basicauth-go"
	"net/http"

	"github.com/766b/chi-prometheus"
	"github.com/go-chi/chi/v5"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

// MetricsMiddleware is the request logger that provides metrics to prometheus
func metricsMiddleware(name string) func(http.Handler) http.Handler {
	return chiprometheus.NewMiddleware(name)
}

func metricsMount(r chi.Router, username, password string) {
	r.Route("/metrics", func(r chi.Router) {
		r.Use(basicauth.New("Metrics", map[string][]string{
			username: {password},
		}))
		r.Handle("/", promhttp.Handler())
	})
}

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: metricsMiddleware, metricsMount

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

