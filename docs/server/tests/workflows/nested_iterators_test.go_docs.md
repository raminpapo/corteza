# nested_iterators_test.go

## File Metadata
- **Path**: `server/tests/workflows/nested_iterators_test.go`
- **Size**: 774 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package workflows

import (
	"context"
	_ "embed"
	"testing"

	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/expr"
	"github.com/stretchr/testify/require"
)

// make test.integration.workflows TEST_FLAGS="-run Test_nested_iterators -v"
func Test_nested_iterators(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)

		aux = struct {
			Token string
		}{}

		input, err = expr.NewVars(map[string]interface{}{
			"L1": 3,
			"L2": 3,
			"L3": 3,
		})
	)

	req.NoError(err)

	req.NoError(defStore.TruncateAttachments(ctx))

	loadNewScenario(ctx, t)

	vars, _ := mustExecWorkflow(ctx, t, "nested_iterators", types.WorkflowExecParams{Input: input})

	req.NoError(vars.Decode(&aux))
}

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: Test_nested_iterators

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

