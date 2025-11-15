# 0017_subworkflows_test.go

## File Metadata
- **Path**: `server/tests/workflows/0017_subworkflows_test.go`
- **Size**: 558 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package workflows

import (
	"context"
	"github.com/stretchr/testify/require"
	"testing"

	"github.com/cortezaproject/corteza/server/automation/types"
)

func Test0017_subworkflows(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	type (
		testInput struct {
			Out string
		}
	)
	var (
		aux      = testInput{}
		vars, _  = mustExecWorkflow(ctx, t, "main", types.WorkflowExecParams{})
		expected = testInput{Out: "main + sub"}
	)

	req.NoError(vars.Decode(&aux))
	req.Equal(expected, aux)

}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: Test0017_subworkflows

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

