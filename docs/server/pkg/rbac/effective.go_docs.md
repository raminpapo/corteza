# effective.go

## File Metadata
- **Path**: `server/pkg/rbac/effective.go`
- **Size**: 333 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package rbac

type (
	effective struct {
		Resource  string `json:"resource"`
		Operation string `json:"operation"`
		Allow     bool   `json:"allow"`
	}

	EffectiveSet []effective
)

func (ee *EffectiveSet) Push(res, op string, allow bool) {
	*ee = append(*ee, effective{
		Resource:  res,
		Operation: op,
		Allow:     allow,
	})
}

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

**Functions**: Push

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

