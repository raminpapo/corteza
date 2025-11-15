# platform.cue

## File Metadata
- **Path**: `server/codegen/schema/platform.cue`
- **Size**: 297 bytes
- **Language**: text
- **Lines**: 21

## Source Code

```text
package schema

#platform: {
	ident: #baseHandle | *"corteza"

	options: [...#optionsGroup]

	components: [...{platform: ident} & #component]

	resources: {
		[key=#handle]: #Resource & {
			"handle": key,
			"platform": ident
		}
	}

	// automation: {
	//  types: ....
	//  function ....
	// }
}

```



## Overview

platform: {

This file contains 21 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

