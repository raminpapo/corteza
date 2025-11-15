# messagebus.cue

## File Metadata
- **Path**: `server/app/options/messagebus.cue`
- **Size**: 402 bytes
- **Language**: text
- **Lines**: 21

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

messagebus: schema.#optionsGroup & {
	handle: "messagebus"
	options: {
		Enabled: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Enable messagebus"
		}
		log_enabled: {
			type:        "bool"
			description: "Enable extra logging for messagebus watchers"
		}
	}
	title: "Messaging queue"
}

```



## Overview

This is a text file.

This file contains 21 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

