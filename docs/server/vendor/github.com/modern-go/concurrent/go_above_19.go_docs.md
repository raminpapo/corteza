# go_above_19.go

## File Metadata
- **Path**: `server/vendor/github.com/modern-go/concurrent/go_above_19.go`
- **Size**: 209 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
//+build go1.9

package concurrent

import "sync"

// Map is a wrapper for sync.Map introduced in go1.9
type Map struct {
	sync.Map
}

// NewMap creates a thread safe Map
func NewMap() *Map {
	return &Map{}
}

```



## Overview

+build go1.9
Map is a wrapper for sync.Map introduced in go1.9

This file contains 15 lines of go code.

## Detailed Analysis

**Types**: Map

**Functions**: NewMap

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

