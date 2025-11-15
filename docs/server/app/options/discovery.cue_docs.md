# discovery.cue

## File Metadata
- **Path**: `server/app/options/discovery.cue`
- **Size**: 635 bytes
- **Language**: text
- **Lines**: 31

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

discovery: schema.#optionsGroup & {
	handle: "discovery"
	options: {
		enabled: {
			type:          "bool"
			defaultGoExpr: "false"
			description:   "Enable discovery endpoints"
		}
		debug: {
			type:          "bool"
			defaultGoExpr: "false"
			description:   "Enable discovery related activity info"
		}
		corteza_domain: {
			type:        "string"
			description: "Indicates host of corteza compose webapp"
		}
		base_url: {
			type:        "string"
			description: "Indicates host of corteza discovery server"
		}

	}
	title: "Discovery"
}

```



## Overview

This is a text file.

This file contains 31 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

