# auth_client.go

## File Metadata
- **Path**: `server/system/service/event/auth_client.go`
- **Size**: 615 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
)

var _ = eventbus.ConstraintMaker

// Match returns false if given conditions do not match event & resource internals
func (res authClientBase) Match(c eventbus.ConstraintMatcher) bool {
	return authClientMatch(res.authClient, c)
}

// Handles application matchers
func authClientMatch(r *types.AuthClient, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	// not supported yet
	case "auth-client", "auth-client.handle":
		return c.Match(r.Handle)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: Match, authClientMatch

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

