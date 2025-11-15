# rbac.go

## File Metadata
- **Path**: `server/pkg/envoy/rbac.go`
- **Size**: 1,035 bytes
- **Language**: go
- **Lines**: 41

## Source Code

```go
package envoy

import (
	"fmt"

	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

// FilterRequestedRBACRules returns only RBAC rules relevant for the given resources
func FilterRequestedRBACRules(request resource.InterfaceSet, rules []*resource.RbacRule) (out []*resource.RbacRule) {
	out = make([]*resource.RbacRule, 0, 10)

	// Filter
	dupRuleIndex := make(map[string]bool)
	procResSet(request, func(r resource.Interface) {
		rbacRes, ok := r.(resource.RBACInterface)
		if !ok {
			return
		}

		_, ref, pp := rbacRes.RBACParts()
		resourceRefSet := appendRefSet(pp, ref)

		for _, rule := range rules {
			k := fmt.Sprintf("%s, %s, %d; %d", rule.Res.Resource, rule.Res.Operation, rule.Res.Access, rule.Res.RoleID)
			if dupRuleIndex[k] {
				continue
			}
			dupRuleIndex[k] = true
			ruleRefSet := appendRefSet(rule.RefPath, rule.RefRes)
			// Checking if rule is <= resource since wildflags can be used
			if !ruleRefSet.IsSubset(resourceRefSet) {
				continue
			}

			out = append(out, rule)
		}
	})

	return
}

```



## Overview

This is a go file.

This file contains 41 lines of go code.

## Detailed Analysis

**Functions**: FilterRequestedRBACRules

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

