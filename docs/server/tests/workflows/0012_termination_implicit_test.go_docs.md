# 0012_termination_implicit_test.go

## File Metadata
- **Path**: `server/tests/workflows/0012_termination_implicit_test.go`
- **Size**: 503 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	autTypes "github.com/cortezaproject/corteza/server/automation/types"
	"github.com/stretchr/testify/require"
)

func Test0012_termination_implicit(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	var (
		_, trace = mustExecWorkflow(ctx, t, "testing", autTypes.WorkflowExecParams{})
	)

	req.Len(trace, 2)
	req.Equal(uint64(10), trace[0].StepID)
	req.Equal(uint64(0), trace[1].StepID)
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Test0012_termination_implicit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

