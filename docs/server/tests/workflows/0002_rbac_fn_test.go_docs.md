# 0002_rbac_fn_test.go

## File Metadata
- **Path**: `server/tests/workflows/0002_rbac_fn_test.go`
- **Size**: 686 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/rbac"
	"github.com/stretchr/testify/require"
)

func Test0002_rbac_fn(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	req.Len(rbac.Global().Rules(), 0)

	var (
		aux = struct {
			CanCurrentRead string
			CanOtherRead   string
		}{}
		vars, _ = mustExecWorkflow(ctx, t, "check-and-grant", types.WorkflowExecParams{})
	)

	req.NoError(vars.Decode(&aux))
	req.Equal("y", aux.CanCurrentRead)
	req.Equal("n", aux.CanOtherRead)
	req.Len(rbac.Global().Rules(), 1)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: Test0002_rbac_fn

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

