# type.go

## File Metadata
- **Path**: `server/pkg/flag/types/type.go`
- **Size**: 463 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package types

type (
	Flag struct {
		// Kind of the flagged resource
		Kind string
		// ID if the flagged resource
		ResourceID uint64
		// The owner of this flag; 0 = everyone
		OwnedBy uint64

		Name   string
		Active bool
	}

	// @todo codegen this thing
	FlagSet []*Flag

	FlagFilter struct {
		Kind       string
		ResourceID []uint64
		OwnedBy    []uint64
		Name       []string
		Limit      uint
	}
)

const (
	FlagResourceType = "corteza::generic:flag"
)

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

