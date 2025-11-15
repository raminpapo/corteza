# component.cue

## File Metadata
- **Path**: `server/federation/component.cue`
- **Size**: 738 bytes
- **Language**: text
- **Lines**: 30

## Source Code

```text
package federation

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

component: schema.#component & {
	handle: "federation"

	resources: {
		"node":           node
		"node-sync":      nodeSync
		"exposed-module": exposedModule
		"shared-module":  sharedModule
		"module-mapping": moduleMapping
	}

	envoy: {
		omit: true
	}

	rbac: operations: {
		"grant": description:           "Manage federation permissions"
		"pair": description:            "Pair federation nodes"
		"settings.read": description:   "Read settings"
		"settings.manage": description: "Manage settings"
		"node.create": description:     "Create new federation node"
		"nodes.search": description:    "List, search or filter federation nodes"
	}
}

```



## Overview

This is a text file.

This file contains 30 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

