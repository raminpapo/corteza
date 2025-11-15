# slice.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cast2/slice.go`
- **Size**: 190 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package cast2

// Anys converts any kinds of values to a []any slice
func Anys[C any](in ...C) (out []any) {
	out = make([]any, len(in))

	for i := range in {
		out[i] = in[i]
	}

	return
}

```



## Overview

Anys converts any kinds of values to a []any slice

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: Anys

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

