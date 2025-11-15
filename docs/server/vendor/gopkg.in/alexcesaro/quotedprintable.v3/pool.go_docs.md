# pool.go

## File Metadata
- **Path**: `server/vendor/gopkg.in/alexcesaro/quotedprintable.v3/pool.go`
- **Size**: 335 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
// +build go1.3

package quotedprintable

import (
	"bytes"
	"sync"
)

var bufPool = sync.Pool{
	New: func() interface{} {
		return new(bytes.Buffer)
	},
}

func getBuffer() *bytes.Buffer {
	return bufPool.Get().(*bytes.Buffer)
}

func putBuffer(buf *bytes.Buffer) {
	if buf.Len() > 1024 {
		return
	}
	buf.Reset()
	bufPool.Put(buf)
}

```



## Overview

+build go1.3

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: getBuffer, putBuffer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

