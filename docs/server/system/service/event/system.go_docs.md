# system.go

## File Metadata
- **Path**: `server/system/service/event/system.go`
- **Size**: 755 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/pkg/scheduler"
)

// Match returns false if given conditions do not match event & resource internals
func (res systemOnInterval) Match(c eventbus.ConstraintMatcher) bool {
	return scheduler.OnInterval(c.Values()...)
}

// Match returns false if given conditions do not match event & resource internals
func (res systemOnTimestamp) Match(c eventbus.ConstraintMatcher) bool {
	return scheduler.OnTimestamp(c.Values()...)
}

// Match returns false if given conditions do not match event & resource internals
func (res systemBase) Match(c eventbus.ConstraintMatcher) bool {
	// No constraints are supported for system.
	return false
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: Match, Match, Match

## Related Files

- Test: [system_test.go](./system_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

