# application_test.go

## File Metadata
- **Path**: `server/system/service/event/application_test.go`
- **Size**: 454 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
	"github.com/cortezaproject/corteza/server/system/types"
	"testing"

	"github.com/stretchr/testify/assert"
)

func TestApplicationMatching(t *testing.T) {
	var (
		a   = assert.New(t)
		res = &applicationBase{
			application: &types.Application{Name: "someApp"},
		}

		cApp = eventbus.MustMakeConstraint("application.name", "eq", "someApp")
	)

	a.True(res.Match(cApp))
}

```



## Overview

This is a go file.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: TestApplicationMatching

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

