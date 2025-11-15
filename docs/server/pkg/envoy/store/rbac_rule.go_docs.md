# rbac_rule.go

## File Metadata
- **Path**: `server/pkg/envoy/store/rbac_rule.go`
- **Size**: 585 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package store

import (
	"fmt"

	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/pkg/rbac"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	rbacRule struct {
		cfg *EncoderConfig

		rule *rbac.Rule

		// point to the rbac rule
		refRbacResource string
		refRbacRes      *resource.Ref

		refPathRes []*resource.Ref

		refRole *resource.Ref
		role    *types.Role
	}
)

func rbacResourceErrUnidentifiable(ii resource.Identifiers) error {
	return fmt.Errorf("rbac resource unidentifiable %v", ii.StringSlice())
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: rbacResourceErrUnidentifiable

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

