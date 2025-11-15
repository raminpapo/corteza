# component.cue

## File Metadata
- **Path**: `server/automation/component.cue`
- **Size**: 750 bytes
- **Language**: text
- **Lines**: 24

## Source Code

```text
package automation

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

component: schema.#component & {
	handle: "automation"

	resources: {
		"workflow": workflow
		"session":  session
		"trigger":  trigger
	}

	rbac: operations: {
		"grant": description:                        "Manage automation permissions"
		"workflow.create": description:              "Create workflows"
		"triggers.search": description:              "List, search or filter triggers"
		"sessions.search": description:              "List, search or filter sessions"
		"workflows.search": description:             "List, search or filter workflows"
		"resource-translations.manage": description: "List, search, create, or update resource translations"
	}
}

```



## Overview

This is a text file.

This file contains 24 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

