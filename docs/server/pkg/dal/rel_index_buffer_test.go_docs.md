# rel_index_buffer_test.go

## File Metadata
- **Path**: `server/pkg/dal/rel_index_buffer_test.go`
- **Size**: 796 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package dal

import (
	"testing"

	"github.com/stretchr/testify/require"
)

func TestRelIndexBuffer(t *testing.T) {
	cc := newRelIndexBuffer("a", "b")

	cc.add((&Row{}).WithValue("a", 0, 1).WithValue("b", 0, "a"))

	require.Len(t, cc.rows, 1)
	require.Equal(t, 1, cc.min["a"])
	require.Equal(t, 1, cc.max["a"])
	require.Equal(t, "a", cc.min["b"])
	require.Equal(t, "a", cc.max["b"])

	cc.add((&Row{}).WithValue("a", 0, -1).WithValue("b", 0, "a"))
	require.Equal(t, -1, cc.min["a"])
	require.Equal(t, 1, cc.max["a"])
	require.Equal(t, "a", cc.min["b"])
	require.Equal(t, "a", cc.max["b"])

	cc.add((&Row{}).WithValue("a", 0, 2).WithValue("b", 0, "aa"))
	require.Equal(t, -1, cc.min["a"])
	require.Equal(t, 2, cc.max["a"])
	require.Equal(t, "a", cc.min["b"])
	require.Equal(t, "aa", cc.max["b"])
}

```



## Overview

This is a go file.

This file contains 31 lines of go code.

## Detailed Analysis

**Functions**: TestRelIndexBuffer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

