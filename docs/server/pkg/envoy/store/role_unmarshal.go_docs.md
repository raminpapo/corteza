# role_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/role_unmarshal.go`
- **Size**: 392 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newRole(rl *types.Role) *role {
	return &role{
		rl: rl,
	}
}

func (rl *role) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewRole(rl.rl),
	)
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: newRole, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

