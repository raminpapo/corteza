# 0003_role_members_test.go

## File Metadata
- **Path**: `server/tests/workflows/0003_role_members_test.go`
- **Size**: 1,154 bytes
- **Language**: go
- **Lines**: 50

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

func Test0003_role_members(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	req.NoError(defStore.TruncateRoleMembers(ctx))
	req.NoError(defStore.TruncateUsers(ctx))
	req.NoError(defStore.TruncateRoles(ctx))

	loadScenario(ctx, t)

	var (
		aux = struct {
			UsersPre_r1 sysTypes.UserSet
			TotalPre_r1 uint64
			UsersPre_r2 sysTypes.UserSet
			TotalPre_r2 uint64

			UsersPost_r1 sysTypes.UserSet
			TotalPost_r1 uint64
			UsersPost_r2 sysTypes.UserSet
			TotalPost_r2 uint64
		}{}
		vars, _ = mustExecWorkflow(ctx, t, "role-members", autTypes.WorkflowExecParams{})
	)

	req.NoError(vars.Decode(&aux))

	req.Len(aux.UsersPre_r1, 1)
	req.Equal(uint64(1), aux.TotalPre_r1)
	req.Len(aux.UsersPre_r2, 1)
	req.Equal(uint64(1), aux.TotalPre_r2)

	req.Len(aux.UsersPost_r1, 0)
	req.Equal(uint64(0), aux.TotalPost_r1)
	req.Len(aux.UsersPost_r2, 1)
	req.Equal(uint64(1), aux.TotalPost_r2)
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: Test0003_role_members

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

