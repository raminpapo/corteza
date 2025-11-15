# data_privacy.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/compose/types/data_privacy.go`
- **Size**: 921 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package types

import (
	"github.com/cortezaproject/corteza/server/pkg/filter"
	sysTypes "github.com/cortezaproject/corteza/server/system/types"
)

type (
	PrivacyModule struct {
		Module    PrivacyModuleMeta    `json:"module"`
		Namespace PrivacyNamespaceMeta `json:"namespace"`

		ConnectionID uint64                  `json:"-"`
		Connection   *sysTypes.DalConnection `json:"connection"`
	}

	PrivacyModuleMeta struct {
		ID     uint64         `json:"moduleID,string"`
		Name   string         `json:"name"`
		Handle string         `json:"handle"`
		Fields ModuleFieldSet `json:"fields"`
	}

	PrivacyNamespaceMeta struct {
		ID   uint64 `json:"namespaceID,string"`
		Slug string `json:"slug"`
		Name string `json:"name"`
	}

	PrivacyModuleFilter struct {
		NamespaceID  uint64   `json:"-"`
		ConnectionID []string `json:"connectionID"`

		// Standard helpers for paging and sorting
		filter.Sorting
		filter.Paging
	}
)

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

