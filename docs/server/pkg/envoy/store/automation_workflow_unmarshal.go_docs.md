# automation_workflow_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/automation_workflow_unmarshal.go`
- **Size**: 834 bytes
- **Language**: go
- **Lines**: 38

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

func newAutomationWorkflow(wf *types.Workflow, tt types.TriggerSet, ux *userIndex) *automationWorkflow {
	return &automationWorkflow{
		wf: wf,
		tt: tt,

		ux: ux,
	}
}

func (awf *automationWorkflow) MarshalEnvoy() ([]resource.Interface, error) {
	rs := resource.NewAutomationWorkflow(awf.wf)
	syncUserStamps(rs.Userstamps(), awf.ux)

	for _, t := range awf.tt {
		rt := rs.AddAutomationTrigger(t)
		syncUserStamps(rt.Userstamps(), awf.ux)
	}

	for _, s := range awf.wf.Steps {
		rs.AddAutomationWorkflowStep(s)
	}

	for _, p := range awf.wf.Paths {
		rs.AddAutomationWorkflowPath(p)
	}

	return envoy.CollectNodes(
		rs,
	)
}

```



## Overview

This is a go file.

This file contains 38 lines of go code.

## Detailed Analysis

**Functions**: newAutomationWorkflow, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

