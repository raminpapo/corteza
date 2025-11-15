# shared_module.go

## File Metadata
- **Path**: `server/federation/types/shared_module.go`
- **Size**: 1,207 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package types

import (
	"time"

	"github.com/cortezaproject/corteza/server/pkg/filter"
)

type (
	SharedModule struct {
		ID                         uint64         `json:"moduleID,string"`
		NodeID                     uint64         `json:"nodeID,string"`
		Handle                     string         `json:"handle"`
		Name                       string         `json:"name"`
		ExternalFederationModuleID uint64         `json:"externalFederationModuleID,string"`
		Fields                     ModuleFieldSet `json:"fields"`

		CreatedAt time.Time  `json:"createdAt,omitempty"`
		CreatedBy uint64     `json:"createdBy,string" `
		UpdatedAt *time.Time `json:"updatedAt,omitempty"`
		UpdatedBy uint64     `json:"updatedBy,string,omitempty" `
		DeletedAt *time.Time `json:"deletedAt,omitempty"`
		DeletedBy uint64     `json:"deletedBy,string,omitempty" `
	}

	SharedModuleFilter struct {
		NodeID                     uint64 `json:"nodeID,string"`
		ExternalFederationModuleID uint64 `json:"externalFederationModuleID,string"`

		Handle string `json:"handle"`
		Name   string `json:"name"`
		Query  string `json:"query"`

		Check func(*SharedModule) (bool, error) `json:"-"`

		filter.Sorting
		filter.Paging
	}
)

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

