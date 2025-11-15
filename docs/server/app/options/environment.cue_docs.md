# environment.cue

## File Metadata
- **Path**: `server/app/options/environment.cue`
- **Size**: 270 bytes
- **Language**: text
- **Lines**: 16

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

environment: schema.#optionsGroup & {
	handle: "environment"
	options: {
		environment: {
			defaultValue: "production"
			env:          "ENVIRONMENT"
		}
	}
	title: "Environment"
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

