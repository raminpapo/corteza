# state.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/filter/state.go`
- **Size**: 479 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package filter

import (
	"strconv"
)

type (
	// State for filtering by state,
	// for example: include, exclude or return only deleted values
	State uint
)

// State* constants aid with Filter*
const (
	// StateExcluded do not include entries
	StateExcluded State = 0

	// StateInclusive include entries
	StateInclusive State = 1

	// StateExclusive only entries that have this state
	StateExclusive State = 2
)

func (s State) String() string {
	return strconv.Itoa(int(s))
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

