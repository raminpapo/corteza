# actionlog_functions_test.go

## File Metadata
- **Path**: `server/tests/workflows/actionlog_functions_test.go`
- **Size**: 1,210 bytes
- **Language**: go
- **Lines**: 49

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	automationService "github.com/cortezaproject/corteza/server/automation/service"
	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/actionlog"
	"github.com/cortezaproject/corteza/server/pkg/logger"
	"github.com/cortezaproject/corteza/server/system/automation"
	"github.com/stretchr/testify/require"
)

func Test_actionlog_functions(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	req.NoError(defStore.TruncateActionlogs(ctx))

	//// register action log with storage backend
	automation.ActionlogHandler(
		automationService.Registry(),
		actionlog.NewService(defStore, logger.Default(), logger.Default(), actionlog.NewPolicyAll()),
	)

	loadNewScenario(ctx, t)

	var (
		aux = struct {
			Actions actionlog.ActionSet
		}{}
	)

	vars, _ := mustExecWorkflow(ctx, t, "logger", types.WorkflowExecParams{})
	req.NoError(vars.Decode(&aux))

	// Expecting both, invoker & runner to be same as invoker
	req.Len(aux.Actions, 2)

	//undo action log registration
	automation.ActionlogHandler(
		automationService.Registry(),
		automationService.DefaultActionlog,
	)

}

```



## Overview

This is a go file.

This file contains 49 lines of go code.

## Detailed Analysis

**Functions**: Test_actionlog_functions

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

