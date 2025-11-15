# upgrade.cue

## File Metadata
- **Path**: `server/app/options/upgrade.cue`
- **Size**: 515 bytes
- **Language**: text
- **Lines**: 25

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

upgrade: schema.#optionsGroup & {
	handle: "upgrade"
	title:  "Data store (database) upgrade"

	options: {
		debug: {
			type: "bool"
			description: """
				Enable/disable debug logging.
				    To enable debug logging set `UPGRADE_DEBUG=true`.
				"""
		}
		always: {
			type:          "bool"
			defaultGoExpr: "true"
			description:   "Controls if the upgradable systems should be upgraded when the server starts."
		}
	}
}

```



## Overview

This is a text file.

This file contains 25 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

