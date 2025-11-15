# system.go

## File Metadata
- **Path**: `server/discovery/rest/internal/mapping/system.go`
- **Size**: 1,000 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package mapping

import (
	"context"
	"fmt"

	"github.com/cortezaproject/corteza/server/system/service"
)

type (
	systemAccessControl interface {
		CanSearchUsers(ctx context.Context) bool
		CanSearchRoles(ctx context.Context) bool
		CanSearchApplications(ctx context.Context) bool
		CanSearchAuthClients(ctx context.Context) bool
	}

	systemMapping struct {
		ac systemAccessControl
	}
)

func SystemMapping() *systemMapping {
	return &systemMapping{
		ac: service.DefaultAccessControl,
	}
}

func (svc systemMapping) Users(_ context.Context) ([]*Mapping, error) {
	return []*Mapping{{
		Index: fmt.Sprintf("users"),
		Mapping: map[string]*property{
			"resourceType": {Type: "keyword"},

			"userID": {Type: "long"},

			"email":  {Type: "keyword", Boost: 2},
			"name":   {Type: "keyword", Boost: 10},
			"handle": {Type: "keyword", Boost: 2},

			"created": change(),
			"updated": change(),
			"deleted": change(),

			"suspendedAt": {Type: "date"},

			"security": security(),
		},
	}}, nil
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: SystemMapping, Users

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

