# component.cue

## File Metadata
- **Path**: `server/compose/component.cue`
- **Size**: 876 bytes
- **Language**: text
- **Lines**: 30

## Source Code

```text
package compose

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

component: schema.#component & {
	handle: "compose"

	resources: {
		"attachment":          attachment
		"chart":               chart
		"module":              module
		"module-field":        moduleField
		"namespace":           namespace
		"page":                page
		"page-layout":         pageLayout
		"record":              record
		"record-revision":     record_revision
	}

	rbac: operations: {
		"settings.read": description:                "Read settings"
		"settings.manage": description:              "Manage settings"
		"namespace.create": description:             "Create namespace"
		"namespaces.search": description:            "List, search or filter namespaces"
		"resource-translations.manage": description: "List, search, create, or update resource translations"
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

