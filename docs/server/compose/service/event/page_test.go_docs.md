# page_test.go

## File Metadata
- **Path**: `server/compose/service/event/page_test.go`
- **Size**: 549 bytes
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

func TestPageMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &pageBase{
			page:      &types.Page{Handle: "ph1"},
			namespace: &types.Namespace{Slug: "slg1"},
		}

		cPge = eventbus.MustMakeConstraint("page", "eq", "ph1")
		cNms = eventbus.MustMakeConstraint("namespace", "eq", "slg1")
	)

	a.True(res.Match(cPge))
	a.True(res.Match(cNms))
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: TestPageMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

