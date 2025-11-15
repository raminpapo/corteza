# db.cue

## File Metadata
- **Path**: `server/app/options/db.cue`
- **Size**: 322 bytes
- **Language**: text
- **Lines**: 17

## Source Code

```text
package options

import (
	"github.com/cortezaproject/corteza/server/codegen/schema"
)

DB: schema.#optionsGroup & {
	handle: "DB"
	options: {
		DSN: {
			defaultValue: "sqlite3://file::memory:?cache=shared&mode=memory"
			description:  "Database connection string."
		}
		
	}
	title: "Connection to data store backend"
}

```



## Overview

This is a text file.

This file contains 17 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

