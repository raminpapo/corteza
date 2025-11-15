# docs.options.cue

## File Metadata
- **Path**: `server/codegen/docs.options.cue`
- **Size**: 415 bytes
- **Language**: text
- **Lines**: 24

## Source Code

```text
package codegen

import (
	"github.com/cortezaproject/corteza/server/app"
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

[...schema.#codegen] &
[
	{
		template: "docs/options.adoc.tpl"
		output:   "src/modules/generated/partials/env-options.gen.adoc"
		payload: {
			groups: [
				for g in app.corteza.options {
					title: g.title
					intro?: g.intro

					options: g.options
				},
			]
		}
	},
]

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

