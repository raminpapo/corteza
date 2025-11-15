# trigger_test.go

## File Metadata
- **Path**: `server/automation/service/trigger_test.go`
- **Size**: 1,104 bytes
- **Language**: go
- **Lines**: 52

## Source Code

```go
package service

import (
	"github.com/cortezaproject/corteza/server/automation/types"
	sysEvent "github.com/cortezaproject/corteza/server/system/service/event"
	"github.com/stretchr/testify/require"
	"testing"
)

func TestValidateWorkflowTriggersEmpty(t *testing.T) {
	var (
		req = require.New(t)

		issues = validateWorkflowTriggers(
			&types.Workflow{},
		)
	)

	req.Empty(issues)
}
func TestValidateWorkflowTriggersRunAs(t *testing.T) {
	var (
		req = require.New(t)
		soi = sysEvent.SystemOnInterval()

		issues = validateWorkflowTriggers(
			&types.Workflow{},
			&types.Trigger{
				Enabled:      true,
				ResourceType: soi.ResourceType(),
				EventType:    soi.EventType(),
			},
		)
	)

	req.Len(issues, 1)
	req.Contains(issues[0].String(), "requires run-as to be set")
}

func TestValidateWorkflowTriggersSubWorkflow(t *testing.T) {
	var (
		req = require.New(t)

		issues = validateWorkflowTriggers(
			&types.Workflow{Meta: &types.WorkflowMeta{SubWorkflow: true}},
			&types.Trigger{Enabled: true},
		)
	)

	req.Len(issues, 1)
	req.Contains(issues[0].String(), "marked as sub-workflow")
}

```



## Overview

This is a go file.

This file contains 52 lines of go code.

## Detailed Analysis

**Functions**: TestValidateWorkflowTriggersEmpty, TestValidateWorkflowTriggersRunAs, TestValidateWorkflowTriggersSubWorkflow

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

