# template.cue

## File Metadata
- **Path**: `server/app/options/template.cue`
- **Size**: 425 bytes
- **Language**: text
- **Lines**: 22

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

template: schema.#optionsGroup & {
	handle: "template"
	title:  "Rendering engine"

	options: {
		renderer_gotenberg_address: {
			defaultGoExpr: ""
			description:   "Gotenberg rendering container address."
		}

		renderer_gotenberg_enabled: {
			type:        "bool"
			description: "Is Gotenberg rendering container enabled."
		}
	}
}

```



## Overview

This is a text file.

This file contains 22 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

