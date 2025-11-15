# user.go

## File Metadata
- **Path**: `server/system/service/event/user.go`
- **Size**: 578 bytes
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
func (res userBase) Match(c eventbus.ConstraintMatcher) bool {
	return userMatch(res.user, c)
}

// Handles user matchers
func userMatch(r *types.User, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "user", "user.handle":
		return r != nil && c.Match(r.Handle)
	case "user.email":
		return r != nil && c.Match(r.Email)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Match, userMatch

## Related Files

- Test: [user_test.go](./user_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

