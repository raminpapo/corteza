# 0013_gateway_exclusive_test.go

## File Metadata
- **Path**: `server/tests/workflows/0013_gateway_exclusive_test.go`
- **Size**: 1,261 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	autTypes "github.com/cortezaproject/corteza/server/automation/types"
	"github.com/stretchr/testify/require"
)

func Test0013_gateway_exclusive(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	t.Run("first path match", func(t *testing.T) {
		_, trace := mustExecWorkflow(ctx, t, "case1", autTypes.WorkflowExecParams{})

		req.Len(trace, 4)
		req.Equal(uint64(10), trace[0].StepID)
		req.Equal(uint64(11), trace[1].StepID)
		req.Equal(uint64(14), trace[2].StepID)
		req.Equal(uint64(0), trace[3].StepID)
	})

	t.Run("second path match", func(t *testing.T) {
		_, trace := mustExecWorkflow(ctx, t, "case2", autTypes.WorkflowExecParams{})

		req.Len(trace, 4)
		req.Equal(uint64(10), trace[0].StepID)
		req.Equal(uint64(12), trace[1].StepID)
		req.Equal(uint64(14), trace[2].StepID)
		req.Equal(uint64(0), trace[3].StepID)
	})

	t.Run("default path match", func(t *testing.T) {
		_, trace := mustExecWorkflow(ctx, t, "case3", autTypes.WorkflowExecParams{})

		req.Len(trace, 4)
		req.Equal(uint64(10), trace[0].StepID)
		req.Equal(uint64(13), trace[1].StepID)
		req.Equal(uint64(14), trace[2].StepID)
		req.Equal(uint64(0), trace[3].StepID)
	})
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: Test0013_gateway_exclusive

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

