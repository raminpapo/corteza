# module_mapping.go

## File Metadata
- **Path**: `server/federation/types/module_mapping.go`
- **Size**: 849 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package types

import (
	"github.com/cortezaproject/corteza/server/pkg/filter"
)

type (
	ModuleMapping struct {
		NodeID             uint64                `json:"nodeID,string"`
		FederationModuleID uint64                `json:"federationModuleID,string"`
		ComposeModuleID    uint64                `json:"composeModuleID,string"`
		ComposeNamespaceID uint64                `json:"composeNamespaceID,string"`
		FieldMapping       ModuleFieldMappingSet `json:"fields"`
	}

	ModuleMappingFilter struct {
		NodeID             uint64 `json:"nodeID"`
		ComposeModuleID    uint64 `json:"composeModuleID"`
		ComposeNamespaceID uint64 `json:"composeNamespaceID"`
		FederationModuleID uint64 `json:"federationModuleID"`
		Query              string `json:"query"`

		Check func(*ModuleMapping) (bool, error) `json:"-"`

		filter.Sorting
		filter.Paging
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

