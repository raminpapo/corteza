# compose_module_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/compose_module_unmarshal.go`
- **Size**: 724 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

func newComposeModule(mod *types.Module) *composeModule {
	return &composeModule{
		mod: mod,
	}
}

func (mod *composeModule) MarshalEnvoy() ([]resource.Interface, error) {
	refNs := resource.MakeNamespaceRef(mod.mod.NamespaceID, "", "")
	refMod := resource.MakeModuleRef(mod.mod.ID, mod.mod.Handle, mod.mod.Name)

	rMod := resource.NewComposeModule(mod.mod, refNs)
	for _, f := range mod.mod.Fields {
		r := resource.NewComposeModuleField(f, refNs, refMod)
		rMod.AddField(r)
	}

	return envoy.CollectNodes(
		rMod,
	)
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: newComposeModule, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

