# auth_test.go

## File Metadata
- **Path**: `server/system/service/event/auth_test.go`
- **Size**: 410 bytes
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

func TestAuthMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &authBase{
			user: &types.User{Handle: "user"},
		}

		cUsr = eventbus.MustMakeConstraint("user", "eq", "user")
	)

	a.True(res.Match(cUsr))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: TestAuthMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

