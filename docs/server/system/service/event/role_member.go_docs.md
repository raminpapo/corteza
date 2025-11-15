# role_member.go

## File Metadata
- **Path**: `server/system/service/event/role_member.go`
- **Size**: 368 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

// Match returns false if given conditions do not match event & resource internals
func (res roleMemberBase) Match(c eventbus.ConstraintMatcher) bool {
	return eventbus.MatchFirst(
		func() bool { return userMatch(res.user, c) },
		func() bool { return roleMatch(res.role, c) },
	)
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: Match

## Related Files

- Test: [role_member_test.go](./role_member_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

