# component.cue

## File Metadata
- **Path**: `server/codegen/schema/component.cue`
- **Size**: 539 bytes
- **Language**: text
- **Lines**: 32

## Source Code

```text
package schema

import (
	"strings"
)

#component: #_base & {
	// copy field values from #_base
	handle: handle, ident: ident, expIdent: expIdent

	label:    strings.ToTitle(ident)
	platform: #baseHandle

	resources: {
		[key=_]: {"handle": key, "component": handle, "platform": platform} & #Resource
	}

	fqrt: platform + "::" + handle

	envoy: {
		omit: bool | *false
	}

	// All known RBAC operations for this component
	rbac: #rbacComponent & {
		operations: {
			grant: {
				description: "Manage \(handle) permissions"
			}
		}
	}
}

```



## Overview

This is a text file.

This file contains 32 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

