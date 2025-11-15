# 0003_create_user_test.go

## File Metadata
- **Path**: `server/tests/workflows/0003_create_user_test.go`
- **Size**: 543 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package workflows

import (
	"context"
	"testing"

	autTypes "github.com/cortezaproject/corteza/server/automation/types"
	sysTypes "github.com/cortezaproject/corteza/server/system/types"
	"github.com/stretchr/testify/require"
)

func Test0003_create_user(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	loadScenario(ctx, t)

	var (
		aux = struct {
			User *sysTypes.User
		}{}
		vars, _ = mustExecWorkflow(ctx, t, "create-user", autTypes.WorkflowExecParams{})
	)

	req.NoError(vars.Decode(&aux))
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: Test0003_create_user

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

