# shared.cue

## File Metadata
- **Path**: `server/codegen/schema/shared.cue`
- **Size**: 947 bytes
- **Language**: text
- **Lines**: 39

## Source Code

```text
package schema

import (
	"strings"
)


// Identifier
#ident: =~"^[a-z][a-zA-Z0-9_]*$"

// Exported identifier
#expIdent: =~"^[A-Z][a-zA-Z0-9_]*$"

// More liberal then identifier, allows underscores and dots
#handle: =~"^[A-Za-z][a-zA-Z0-9_\\-\\.]*[a-zA-Z0-9]+$"

// More liberal then identifier
#baseHandle: =~"^[a-z][a-z0-9-]*[a-z0-9]+$"

#_base: {
	// lowercase dash-separated words
	// used to build ident and exported identifiers
	handle: #baseHandle
	_words: strings.Replace(strings.Replace(strings.Replace(handle, "-", " ", -1), "_", " ", -1), ".", " ", -1)

	// lowercase (unexported, golang) identifier
	ident: #ident | *strings.ToCamel(strings.Replace(strings.ToTitle(_words), " ", "", -1))

	// plural
	identPlural: #ident | *"\(ident)s"

	// uppercase (exported, golang) identifier
	expIdent: #expIdent | *strings.Replace(strings.ToTitle(_words), " ", "", -1)

	// plural exported
	expIdentPlural: #expIdent | *"\(expIdent)s"

	...
}

```



## Overview

This is a text file.

This file contains 39 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

