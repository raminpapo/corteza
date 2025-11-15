# role.go

## File Metadata
- **Path**: `server/system/service/event/role.go`
- **Size**: 552 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
)

// Match returns false if given conditions do not match event & resource internals
func (res roleBase) Match(c eventbus.ConstraintMatcher) bool {
	return roleMatch(res.role, c)
}

// Handles role matchers
func roleMatch(r *types.Role, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "role", "role.handle":
		return c.Match(r.Handle)
	case "role.name":
		return c.Match(r.Name)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Match, roleMatch

## Related Files

- Test: [role_test.go](./role_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

