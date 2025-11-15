# 0011_termination_explicit_test.go

## File Metadata
- **Path**: `server/tests/workflows/0011_termination_explicit_test.go`
- **Size**: 543 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	autTypes "github.com/cortezaproject/corteza/server/automation/types"
	"github.com/stretchr/testify/require"
)

func Test0011_termination_explicit(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	var (
		_, trace = mustExecWorkflow(ctx, t, "testing", autTypes.WorkflowExecParams{})
	)

	req.Len(trace, 3)
	req.Equal(uint64(10), trace[0].StepID)
	req.Equal(uint64(11), trace[1].StepID)
	req.Equal(uint64(0), trace[2].StepID)
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: Test0011_termination_explicit

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

