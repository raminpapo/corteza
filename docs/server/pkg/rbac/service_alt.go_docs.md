# service_alt.go

## File Metadata
- **Path**: `server/pkg/rbac/service_alt.go`
- **Size**: 698 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package rbac

import (
	"context"
	"fmt"
)

type (
	// ServiceAllowAll constructs not-for-production RBAC service
	ServiceAllowAll struct{}
)

func (ServiceAllowAll) Can(Session, string, Resource) bool {
	return true
}

func (ServiceAllowAll) Check([]uint64, string, Resource) (v Access) {
	return Allow
}

func (ServiceAllowAll) FindRulesByRoleID(uint64) (rr RuleSet) {
	return
}
func (ServiceAllowAll) Grant(context.Context, ...*Rule) error {
	return nil
}

func (ServiceAllowAll) Trace(Session, string, Resource) *Trace {
	return nil
}

func (ServiceAllowAll) CloneRulesByRoleID(context.Context, uint64, ...uint64) error {
	return fmt.Errorf(" ServiceAllowAll does not support rule clonning")
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: Can, Check, FindRulesByRoleID, Grant, Trace, CloneRulesByRoleID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

