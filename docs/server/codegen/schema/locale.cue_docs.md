# locale.cue

## File Metadata
- **Path**: `server/codegen/schema/locale.cue`
- **Size**: 1,195 bytes
- **Language**: text
- **Lines**: 54

## Source Code

```text
package schema

import (
	"strings"
	"list"
)

#locale: {
	resourceExpIdent: #expIdent

	// @todo we need a better name here!
	skipSvc: bool | *false

	extended: bool | *false

	resource: {
		type:  string
		const: string | *("\(resourceExpIdent)ResourceTranslationType")
	}

	keys: {
		[key=_]: #localeKey & {
			name:              key
			_resourceExpIdent: resourceExpIdent
		}
	}
}

#localeKey: {
	name:              #handle
	_resourceExpIdent: #expIdent

	path: [...(#ident | {part: #ident, var: bool | *false})] | *([name])

	expandedPath: [ for p in path {
		if (p & {"p": #ident}) != _|_ {p, var: p.var}
		if (p & string) != _|_ {"part": p, var: false}
	}]

	_suffix: strings.Join([ for p in expandedPath {strings.ToTitle(p.part)}], "")

	struct: string | *("LocaleKey" + _resourceExpIdent + _suffix)

	// As soon as we use vars in the path,
	// custom handler must be present
	_hasVars:      list.Contains([ for p in path {p.var | false}], true)
	customHandler: bool | *_hasVars

	if customHandler {
		decodeFunc:  string | *("decodeTranslations" + _suffix)
		encodeFunc:  string | *("encodeTranslations" + _suffix)
		serviceFunc: string | *("handle" + _resourceExpIdent + _suffix)
	}
}

```



## Overview

This is a text file.

This file contains 54 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

