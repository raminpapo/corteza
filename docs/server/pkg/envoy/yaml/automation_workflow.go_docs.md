# automation_workflow.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/automation_workflow.go`
- **Size**: 1,334 bytes
- **Language**: go
- **Lines**: 63

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

type (
	automationWorkflow struct {
		res      *types.Workflow
		triggers automationTriggerSet
		steps    automationWorkflowStepSet
		paths    automationWorkflowPathSet

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac rbacRuleSet
	}
	automationWorkflowSet []*automationWorkflow

	automationTrigger struct {
		res *types.Trigger

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}
	automationTriggerSet []*automationTrigger

	automationWorkflowStep struct {
		res *types.WorkflowStep

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}
	automationWorkflowStepSet []*automationWorkflowStep

	automationWorkflowPath struct {
		res *types.WorkflowPath

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}
	automationWorkflowPathSet []*automationWorkflowPath
)

func (nn automationWorkflowSet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.encoderConfig = cfg
	}
}

```



## Overview

This is a go file.

This file contains 63 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder

## Related Files

- Test: [automation_workflow_test.go](./automation_workflow_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

