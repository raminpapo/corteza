# webapp.cue

## File Metadata
- **Path**: `server/app/options/webapp.cue`
- **Size**: 242 bytes
- **Language**: text
- **Lines**: 15

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

webapp: schema.#optionsGroup & {
	handle: "webapp"

	options: {
		scss_dir_path: {
			description:  "Path to custom SCSS source files directory"
		}
	}
}

```



## Overview

This is a text file.

This file contains 15 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

