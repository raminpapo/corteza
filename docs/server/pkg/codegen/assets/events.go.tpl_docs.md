# events.go.tpl

## File Metadata
- **Path**: `server/pkg/codegen/assets/events.go.tpl`
- **Size**: 654 bytes
- **Language**: text
- **Lines**: 19

## Source Code

```text
package {{ .Package }}

import (
    "github.com/cortezaproject/corteza/server/pkg/eventbus"
)

var _=eventbus.ConstraintMaker

// Match returns false if given conditions do not match event & resource internals
func (res {{ camelCase .ResourceIdent "base" }}) Match(c eventbus.ConstraintMatcher) bool {
	// By default we match no mather what kind of constraints we receive
	//
	// Function will be called multiple times - once for every trigger constraint
	// All should match (return true):
	//   constraint#1 AND constraint#2 AND constraint#3 ...
	//
	// When there are multiple values, Match() can decide how to treat them (OR, AND...)
	return true
}

```



## Overview

This is a text file.

This file contains 19 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

