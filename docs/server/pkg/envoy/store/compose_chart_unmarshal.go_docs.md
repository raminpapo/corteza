# compose_chart_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/compose_chart_unmarshal.go`
- **Size**: 681 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

func newComposeChart(chr *types.Chart) *composeChart {
	return &composeChart{
		chr: chr,
	}
}

func (chr *composeChart) MarshalEnvoy() ([]resource.Interface, error) {
	refNs := resource.MakeNamespaceRef(chr.chr.NamespaceID, "", "")
	refMods := make(resource.RefSet, 0, 2)
	for _, r := range chr.chr.Config.Reports {
		refMods = append(refMods, resource.MakeModuleRef(r.ModuleID, "", ""))
	}

	return envoy.CollectNodes(
		resource.NewComposeChart(chr.chr, refNs, refMods),
	)
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: newComposeChart, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

