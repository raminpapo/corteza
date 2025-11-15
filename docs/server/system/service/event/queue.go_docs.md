# queue.go

## File Metadata
- **Path**: `server/system/service/event/queue.go`
- **Size**: 524 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
)

var _ = eventbus.ConstraintMaker

// Match returns false if given conditions do not match event & resource internals
func (res queueBase) Match(c eventbus.ConstraintMatcher) bool {
	return queueMatch(res.payload, c)
}

func queueMatch(r *types.QueueMessage, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "payload.queue":
		return c.Match(r.Queue)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: Match, queueMatch

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

