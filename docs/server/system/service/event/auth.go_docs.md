# auth.go

## File Metadata
- **Path**: `server/system/service/event/auth.go`
- **Size**: 258 bytes
- **Language**: go
- **Lines**: 8

## Source Code

```go
package event

import "github.com/cortezaproject/corteza/server/pkg/eventbus"

// Match returns false if given conditions do not match event & resource internals
func (res authBase) Match(c eventbus.ConstraintMatcher) bool {
	return userMatch(res.user, c)
}

```



## Overview

Match returns false if given conditions do not match event & resource internals

This file contains 8 lines of go code.

## Detailed Analysis

**Functions**: Match

## Related Files

- Test: [auth_test.go](./auth_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

