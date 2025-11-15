# namespace.go

## File Metadata
- **Path**: `server/compose/service/event/namespace.go`
- **Size**: 614 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

// Match returns false if given conditions do not match event & resource internals
func (res namespaceBase) Match(c eventbus.ConstraintMatcher) bool {
	return namespaceMatch(res.namespace, c)
}

// Handles namespace matchers
func namespaceMatch(r *types.Namespace, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "namespace", "namespace.slug", "namespace.handle":
		return c.Match(r.Slug)
	case "namespace.name":
		return c.Match(r.Name)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Match, namespaceMatch

## Related Files

- Test: [namespace_test.go](./namespace_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

