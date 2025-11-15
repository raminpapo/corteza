# resource_translation_references_automation.gen.go

## File Metadata
- **Path**: `server/pkg/envoy/resource/resource_translation_references_automation.gen.go`
- **Size**: 699 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package resource

// This file is auto-generated.
//
// Changes to this file may cause incorrect behavior and will be lost if
// the code is regenerated.
//

// Definitions file that controls how this file is generated:
// - automation.workflow.yaml

import (
	"github.com/cortezaproject/corteza/server/automation/types"
)

// AutomationWorkflowResourceTranslationReferences generates Locale references
//
// Resources with "envoy: false" are skipped
//
// This function is auto-generated
func AutomationWorkflowResourceTranslationReferences(workflow string) (res *Ref, pp []*Ref, err error) {
	res = &Ref{ResourceType: types.WorkflowResourceType, Identifiers: MakeIdentifiers(workflow)}

	return
}

```



## Overview

This file is auto-generated.

Changes to this file may cause incorrect behavior and will be lost if
the code is regenerated.

Definitions file that controls how this file is generated:
- automation.workflow.yaml

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: AutomationWorkflowResourceTranslationReferences

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

