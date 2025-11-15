# limit.cue

## File Metadata
- **Path**: `server/app/options/limit.cue`
- **Size**: 292 bytes
- **Language**: text
- **Lines**: 16

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

limit: schema.#optionsGroup & {
	handle: "limit"
	options: {
		system_users: {
			type:        "int"
			description: "Maximum number of valid (not deleted, not suspended) users"
		}
	}
	title: "Limits"
}

```



## Overview

This is a text file.

This file contains 16 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

