# filter.go

## File Metadata
- **Path**: `server/pkg/apigw/filter/filter.go`
- **Size**: 415 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package filter

import (
	"github.com/cortezaproject/corteza/server/pkg/apigw/types"
)

const (
	PreFilterWeight = iota
	ProcesserWeight
	PostFilterWeight
)

func FilterWeight(w int, t types.FilterKind) int {
	mul := PreFilterWeight

	switch t {
	case types.PreFilter:
		mul = PreFilterWeight
	case types.Processer:
		mul = ProcesserWeight
	case types.PostFilter:
		mul = PostFilterWeight
	}

	return mul*100 + w
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: FilterWeight

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

