# codegen.cue

## File Metadata
- **Path**: `server/codegen/schema/codegen.cue`
- **Size**: 217 bytes
- **Language**: text
- **Lines**: 19

## Source Code

```text
package schema

#_ioSpec: {
	template: string
	output:   string

	syntax: string | *"go"
	if output =~ "\\.adoc$" {
		syntax: "adoc"
	}
}

#codegen: {
	#_ioSpec
	payload: _
} | {
		bulk?: [...#_ioSpec]
		payload: _
}

```



## Overview

_ioSpec: {

This file contains 19 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

