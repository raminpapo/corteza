# module.go

## File Metadata
- **Path**: `server/compose/service/event/module.go`
- **Size**: 680 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

// Match returns false if given conditions do not match event & resource internals
func (res moduleBase) Match(c eventbus.ConstraintMatcher) bool {
	return eventbus.MatchFirst(
		func() bool { return moduleMatch(res.module, c) },
		func() bool { return namespaceMatch(res.namespace, c) },
	)
}

// Handles module matchers
func moduleMatch(r *types.Module, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "module", "module.handle":
		return c.Match(r.Handle)
	case "module.name":
		return c.Match(r.Name)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Match, moduleMatch

## Related Files

- Test: [module_test.go](./module_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

