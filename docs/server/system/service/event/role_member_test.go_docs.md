# role_member_test.go

## File Metadata
- **Path**: `server/system/service/event/role_member_test.go`
- **Size**: 546 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestRoleMemberMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &roleMemberBase{
			role: &types.Role{Handle: "admin"},
			user: &types.User{Handle: "user"},
		}

		cRol = eventbus.MustMakeConstraint("role", "eq", "admin")
		cUsr = eventbus.MustMakeConstraint("user", "eq", "user")
	)

	a.True(res.Match(cRol))
	a.True(res.Match(cUsr))
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: TestRoleMemberMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

