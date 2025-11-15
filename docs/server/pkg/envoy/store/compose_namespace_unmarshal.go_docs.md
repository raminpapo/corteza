# compose_namespace_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/compose_namespace_unmarshal.go`
- **Size**: 458 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

func newComposeNamespace(ns *types.Namespace) *composeNamespace {
	return &composeNamespace{
		ns: ns,
	}
}

func (ns *composeNamespace) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewComposeNamespace(ns.ns),
	)
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: newComposeNamespace, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

