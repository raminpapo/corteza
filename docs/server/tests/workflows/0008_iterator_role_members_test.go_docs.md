# 0008_iterator_role_members_test.go

## File Metadata
- **Path**: `server/tests/workflows/0008_iterator_role_members_test.go`
- **Size**: 1,461 bytes
- **Language**: go
- **Lines**: 57

## Source Code

```go
package workflows

import (
	"context"
	"fmt"
	"testing"

	autTypes "github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/expr"
	"github.com/cortezaproject/corteza/server/pkg/wfexec"
	"github.com/cortezaproject/corteza/server/system/automation"
	"github.com/stretchr/testify/require"
)

func Test0008_iterator_role_members(t *testing.T) {
	wfexec.MaxIteratorBufferSize = wfexec.DefaultMaxIteratorBufferSize
	defer func() {
		wfexec.MaxIteratorBufferSize = wfexec.DefaultMaxIteratorBufferSize
	}()

	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)
	)

	req.NoError(defStore.TruncateRoleMembers(ctx))
	req.NoError(defStore.TruncateRoles(ctx))
	req.NoError(defStore.TruncateUsers(ctx))

	loadScenario(ctx, t)
	addRoleMember(ctx, req, "r1", "u1", "u2", "u3", "u4", "u5")

	var (
		_, trace = mustExecWorkflow(ctx, t, "testing", autTypes.WorkflowExecParams{})
	)

	// 6x iterator, 5x continue, 1x terminator, 1x completed
	req.Len(trace, 13)

	// there are 4 iterator calls; each on the *2 index
	ctr := int64(-1)
	for j := 0; j <= 4; j++ {
		ix := j * 2
		ctr++

		frame := trace[ix]
		req.Equal(uint64(10), frame.StepID)

		i, err := expr.Integer{}.Cast(frame.Results.GetValue()["i"])
		req.NoError(err)
		req.Equal(ctr, i.Get().(int64))

		usr, err := automation.NewUser(frame.Results.GetValue()["u"])
		req.NoError(err)
		req.Equal(fmt.Sprintf("u%d", ctr+1), usr.GetValue().Handle)
	}
}

```



## Overview

This is a go file.

This file contains 57 lines of go code.

## Detailed Analysis

**Functions**: Test0008_iterator_role_members

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

