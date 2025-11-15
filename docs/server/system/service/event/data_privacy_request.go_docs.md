# data_privacy_request.go

## File Metadata
- **Path**: `server/system/service/event/data_privacy_request.go`
- **Size**: 629 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package event

import (
	"github.com/cortezaproject/corteza/server/pkg/eventbus"
)

var _ = eventbus.ConstraintMaker

// Match returns false if given conditions do not match event & resource internals
func (res dataPrivacyRequestBase) Match(c eventbus.ConstraintMatcher) bool {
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

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: Match

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

