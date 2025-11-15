# module_test.go

## File Metadata
- **Path**: `server/compose/service/event/module_test.go`
- **Size**: 557 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestModuleMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &moduleBase{
			module:    &types.Module{Handle: "mh1"},
			namespace: &types.Namespace{Slug: "slg1"},
		}

		cMod = eventbus.MustMakeConstraint("module", "eq", "mh1")
		cNms = eventbus.MustMakeConstraint("namespace", "eq", "slg1")
	)

	a.True(res.Match(cMod))
	a.True(res.Match(cNms))
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: TestModuleMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

