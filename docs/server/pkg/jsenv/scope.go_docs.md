# scope.go

## File Metadata
- **Path**: `server/pkg/jsenv/scope.go`
- **Size**: 232 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package jsenv

type (
	globalScope map[string]interface{}
)

func (gs globalScope) Set(k string, i interface{}) {
	gs[k] = i
}

func (gs globalScope) Get(k string) interface{} {
	if v, ok := gs[k]; ok {
		return v
	}

	return nil
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: Set, Get

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

