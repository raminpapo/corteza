# map_test.go

## File Metadata
- **Path**: `server/pkg/cast2/map_test.go`
- **Size**: 546 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package cast2

import (
	"github.com/stretchr/testify/require"
	"testing"
)

func TestMap(t *testing.T) {
	var (
		req = require.New(t)
	)

	{
		target := make(map[string]any)
		req.NoError(Meta([]byte(`{"a":"b"}`), &target))
		req.Equal(map[string]any{"a": "b"}, target)
	}

	{
		target := make(map[string]any)
		req.NoError(Meta(`{"a":"b"}`, &target))
		req.Equal(map[string]any{"a": "b"}, target)
	}

	{
		target := make(map[string]any)
		req.NoError(Meta(map[string]any{"a": "b"}, &target))
		req.Equal(map[string]any{"a": "b"}, target)
	}
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: TestMap

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

