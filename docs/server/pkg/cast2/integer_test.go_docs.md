# integer_test.go

## File Metadata
- **Path**: `server/pkg/cast2/integer_test.go`
- **Size**: 387 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package cast2

import (
	"github.com/stretchr/testify/require"
	"testing"
)

func TestUint64(t *testing.T) {
	var (
		req           = require.New(t)
		target uint64 = 42
	)

	req.NoError(Uint64(nil, &target))
	req.Equal(uint64(0), target)

	req.NoError(Uint64("42", &target))
	req.Equal(uint64(42), target)

	target = 5
	req.Error(Uint64("-42", &target))
	req.Equal(uint64(5), target)
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: TestUint64

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

