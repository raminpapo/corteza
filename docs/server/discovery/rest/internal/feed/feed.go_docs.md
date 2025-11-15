# feed.go

## File Metadata
- **Path**: `server/discovery/rest/internal/feed/feed.go`
- **Size**: 718 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package feed

import (
	"github.com/cortezaproject/corteza/server/pkg/filter"
	"github.com/jmoiron/sqlx/types"
	"time"
)

type (
	Response struct {
		Filter       Filter        `json:"filter"`
		ActivityLogs []ActivityLog `json:"activityLogs"`
	}

	ActivityLog struct {
		ID             uint64         `json:"activityID,string"`
		ResourceID     uint64         `json:"resourceID,string"`
		ResourceType   string         `json:"resourceType"`
		ResourceAction string         `json:"resourceAction"`
		Timestamp      time.Time      `json:"timestamp"`
		Meta           types.JSONText `json:"meta"`
	}

	Filter struct {
		Limit    uint                 `json:"limit"`
		NextPage *filter.PagingCursor `json:"nextPage"`
	}
)

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

