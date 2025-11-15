# feed.go

## File Metadata
- **Path**: `server/discovery/rest/feed.go`
- **Size**: 653 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package rest

import (
	"context"
	"github.com/cortezaproject/corteza/server/discovery/rest/internal/feed"
	"github.com/cortezaproject/corteza/server/discovery/rest/request"
	"time"
)

type (
	feeder struct {
		resActivityLog interface {
			ResourceActivities(ctx context.Context, limit uint, cur string, from *time.Time, to *time.Time) (rsp *feed.Response, err error)
		}
	}
)

func Feed() *feeder {
	return &feeder{
		resActivityLog: feed.ResourceActivity(),
	}
}

func (ctrl feeder) Changes(ctx context.Context, r *request.FeedChanges) (interface{}, error) {
	return ctrl.resActivityLog.ResourceActivities(ctx, r.Limit, r.PageCursor, r.From, r.To)
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Feed, Changes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

