# rbac_rule_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/rbac_rule_unmarshal.go`
- **Size**: 807 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package store

import (
	"strconv"

	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/pkg/rbac"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newRbacRule(rl *rbac.Rule) (*rbacRule, error) {
	res := rl.Resource
	_, ref, pp, err := resource.ParseRule(res)

	return &rbacRule{
		rule: rl,

		refRbacResource: res,
		refRbacRes:      ref,

		refPathRes: pp,

		refRole: resource.MakeRef(types.RoleResourceType, resource.MakeIdentifiers(strconv.FormatUint(rl.RoleID, 10))),
	}, err
}

func (rl *rbacRule) MarshalEnvoy() ([]resource.Interface, error) {
	return envoy.CollectNodes(
		resource.NewRbacRule(rl.rule, rl.refRole, rl.refRbacRes, rl.refRbacResource, rl.refPathRes...),
	)
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: newRbacRule, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

