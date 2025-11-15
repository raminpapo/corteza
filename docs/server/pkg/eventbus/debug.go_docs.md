# debug.go

## File Metadata
- **Path**: `server/pkg/eventbus/debug.go`
- **Size**: 219 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package eventbus

// Debug returns structured debug data
func (b *eventbus) Debug() interface{} {
	var (
		o = make([]*handler, 0, len(b.handlers))
	)

	for _, h := range b.handlers {
		o = append(o, h)
	}

	return o
}

```



## Overview

Debug returns structured debug data

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: Debug

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

