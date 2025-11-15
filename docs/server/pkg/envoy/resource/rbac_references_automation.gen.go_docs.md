# rbac_references_automation.gen.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/rbac_references_automation.gen.go`
- **Size**: 600 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
package resource

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//

import (
	"github.com/cortezaproject/corteza/server/automation/types"
)

// AutomationWorkflowRbacReferences generates RBAC references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func AutomationWorkflowRbacReferences(workflow string) (res *Ref, pp []*Ref, err error) {
	if workflow != "*" {
		res = &Ref{ResourceType: types.WorkflowResourceType, Identifiers: MakeIdentifiers(workflow)}
	}

	return
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.


This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: AutomationWorkflowRbacReferences

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

