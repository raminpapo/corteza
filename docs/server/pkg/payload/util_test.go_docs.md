# util_test.go

## File Metadata
- **Path**: `server/pkg/payload/util_test.go`
- **Size**: 766 bytes
- **Language**: go
- **Lines**: 50

## Source Code

```go
package payload

import (
	"github.com/cortezaproject/corteza/server/pkg/filter"
	"github.com/stretchr/testify/require"
	"testing"
)

func TestParseFilterState(t *testing.T) {
	var (
		req = require.New(t)
	)
	tests := []struct {
		name     string
		input    string
		expected filter.State
	}{
		{
			"invalid string should be Excluded",
			"zero",
			filter.StateExcluded,
		},
		{
			"empty string should be Excluded",
			"0",
			filter.StateExcluded,
		},
		{
			"Excluded",
			"0",
			filter.StateExcluded,
		},
		{
			"Excluded",
			"1",
			filter.StateInclusive,
		},
		{
			"Excluded",
			"2",
			filter.StateExclusive,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			req.Equal(tt.expected, ParseFilterState(tt.input))
		})
	}
}

```



## Overview

This is a go file.

This file contains 50 lines of go code.

## Detailed Analysis

**Functions**: TestParseFilterState

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

