# namespace_test.go

## File Metadata
- **Path**: `server/compose/service/event/namespace_test.go`
- **Size**: 434 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestNamespaceMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &namespaceBase{
			namespace: &types.Namespace{Slug: "slg1"},
		}

		cNms = eventbus.MustMakeConstraint("namespace", "eq", "slg1")
	)

	a.True(res.Match(cNms))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: TestNamespaceMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

