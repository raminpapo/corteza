# role_test.go

## File Metadata
- **Path**: `server/system/service/event/role_test.go`
- **Size**: 412 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestRoleMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &roleBase{
			role: &types.Role{Handle: "admin"},
		}

		cRol = eventbus.MustMakeConstraint("role", "eq", "admin")
	)

	a.True(res.Match(cRol))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: TestRoleMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

