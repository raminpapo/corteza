# page.go

## File Metadata
- **Path**: `server/compose/service/event/page.go`
- **Size**: 669 bytes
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
func (res pageBase) Match(c eventbus.ConstraintMatcher) bool {
	return eventbus.MatchFirst(
		func() bool { return pageMatch(res.page, c) },
		func() bool { return namespaceMatch(res.namespace, c) },
	)
}

// Handles namespace matchers
func pageMatch(r *types.Page, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	case "page", "page.handle":
		return c.Match(r.Handle)
	case "page.title":
		return c.Match(r.Title)
	}

	return false
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Match, pageMatch

## Related Files

- Test: [page_test.go](./page_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

