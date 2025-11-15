# apigw_route.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/apigw_route.go`
- **Size**: 1,708 bytes
- **Language**: go
- **Lines**: 57

## Source Code

```go
package types

import (
	"database/sql/driver"
	"encoding/json"
	"time"

	"github.com/cortezaproject/corteza/server/pkg/sql"

	"github.com/cortezaproject/corteza/server/pkg/filter"
)

type (
	ApigwRoute struct {
		ID       uint64         `json:"routeID,string"`
		Endpoint string         `json:"endpoint"`
		Method   string         `json:"method"`
		Enabled  bool           `json:"enabled"`
		Group    uint64         `json:"group,string"`
		Meta     ApigwRouteMeta `json:"meta"`

		CreatedAt time.Time  `json:"createdAt,omitempty"`
		CreatedBy uint64     `json:"createdBy,string" `
		UpdatedAt *time.Time `json:"updatedAt,omitempty"`
		UpdatedBy uint64     `json:"updatedBy,string,omitempty" `
		DeletedAt *time.Time `json:"deletedAt,omitempty"`
		DeletedBy uint64     `json:"deletedBy,string,omitempty" `
	}

	ApigwRouteMeta struct {
		Debug bool   `json:"debug"`
		Async bool   `json:"async"`
		Desc  string `json:"description"`
	}

	ApigwRouteFilter struct {
		ApigwRouteID []string `json:"apigwRouteID"`
		Route        string   `json:"route"`
		Endpoint     string   `json:"endpoint"`
		Method       string   `json:"method"`

		Deleted  filter.State `json:"deleted"`
		Disabled filter.State `json:"disabled"`

		// Check fn is called by store backend for each resource found function can
		// modify the resource and return false if store should not return it
		//
		// Store then loads additional resources to satisfy the paging parameters
		Check func(*ApigwRoute) (bool, error) `json:"-"`

		filter.Sorting
		filter.Paging
	}
)

func (cc *ApigwRouteMeta) Scan(src any) error          { return sql.ParseJSON(src, cc) }
func (cc ApigwRouteMeta) Value() (driver.Value, error) { return json.Marshal(cc) }

```



## Overview

This is a go file.

This file contains 57 lines of go code.

## Detailed Analysis

**Functions**: Scan, Value

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

