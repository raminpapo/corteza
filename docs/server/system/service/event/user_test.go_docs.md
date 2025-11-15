# user_test.go

## File Metadata
- **Path**: `server/system/service/event/user_test.go`
- **Size**: 439 bytes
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

func TestUserMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &userBase{
			user: &types.User{Email: "user@example.tld"},
		}

		cUsr = eventbus.MustMakeConstraint("user.email", "eq", "user@example.tld")
	)

	a.True(res.Match(cUsr))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: TestUserMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

