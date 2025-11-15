# eventbus.cue

## File Metadata
- **Path**: `server/app/options/eventbus.cue`
- **Size**: 525 bytes
- **Language**: text
- **Lines**: 29

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

eventbus: schema.#optionsGroup & {
	handle: "eventbus"

	imports: [
		"\"time\"",
	]

	options: {
		scheduler_enabled: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Enable eventbus scheduler."
		}
		scheduler_interval: {
			type:        "time.Duration"
			description: "Set time interval for `eventbus` scheduler."

			defaultGoExpr: "time.Minute"
			defaultValue:  "60s"
		}
	}
	title: "Events and scheduler"
}

```



## Overview

This is a text file.

This file contains 29 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

