# stats.go

## File Metadata
- **Path**: `server/system/rest/stats.go`
- **Size**: 514 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package rest

import (
	"context"
	"github.com/cortezaproject/corteza/server/system/rest/request"
	"github.com/cortezaproject/corteza/server/system/service"
)

type (
	Stats struct {
		svc statsService
	}

	statsService interface {
		Metrics(context.Context) (*service.StatisticsMetricsPayload, error)
	}
)

func (Stats) New() *Stats {
	return &Stats{
		svc: service.DefaultStatistics,
	}
}

func (ctrl *Stats) List(ctx context.Context, r *request.StatsList) (interface{}, error) {
	return ctrl.svc.Metrics(ctx)
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: New, List

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

