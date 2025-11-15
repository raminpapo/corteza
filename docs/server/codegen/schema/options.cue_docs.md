# options.cue

## File Metadata
- **Path**: `server/codegen/schema/options.cue`
- **Size**: 1,132 bytes
- **Language**: text
- **Lines**: 49

## Source Code

```text
package schema

import (
	"strings"
)

#_ENV: =~"^[A-Z][A-Z0-9_]*[A-Z0-9]?$"
//#_optName: =~ "^[a-zA-Z][a-zA-Z0-9\\s]*[a-zA-Z0-9]+$"

#optionsGroup: #_base & {
	imports: [...string] | *([])

	handle: #handle

	title:        string | *handle
	description?: string

	env:        #_ENV | *(strings.ToUpper(strings.Replace(handle, "-", "_", -1)))
	_envPrefix: env

	options: {
		[_opt=_]: #option & {
			handle: _opt
			env:    #_ENV | *(_envPrefix + "_" + strings.ToUpper(strings.Replace(handle, " ", "_", -1)))
		}
	}
}

#option: {
	handle: #handle
	_words: strings.Replace(strings.Replace(strings.Replace(handle, "-", " ", -1), "_", " ", -1), ".", " ", -1)

	// lowercased (unexported, golang) identifier
	ident: #ident | *strings.ToCamel(strings.Replace(strings.ToTitle(_words), " ", "", -1))

	// upercased (exported, golang) identifier
	expIdent: #expIdent | *strings.Replace(strings.ToTitle(_words), " ", "", -1)

	type:         string | *"string"
	description?: string

	// Default expression to be used
	defaultGoExpr?: string

	env?: #_ENV

	// Plain default value to use when generating .env.example
	defaultValue?: string
}

```



## Overview

This is a text file.

This file contains 49 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

