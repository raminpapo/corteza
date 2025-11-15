# application.go

## File Metadata
- **Path**: `server/system/service/event/application.go`
- **Size**: 642 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
)

// Match returns false if given conditions do not match event & resource internals
func (res applicationBase) Match(c eventbus.ConstraintMatcher) bool {
	return applicationMatch(res.application, c)
}

// Handles application matchers
func applicationMatch(r *types.Application, c eventbus.ConstraintMatcher) bool {
	switch c.Name() {
	// not supported yet
	//case "application", "application.handle":
	//	return c.Match(r.Handle)
	case "application.name":
		return c.Match(r.Name)

	}

	return false
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: Match, applicationMatch

## Related Files

- Test: [application_test.go](./application_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

