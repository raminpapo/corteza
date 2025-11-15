# pool_go12.go

## File Metadata
- **Path**: `server/vendor/gopkg.in/alexcesaro/quotedprintable.v3/pool_go12.go`
- **Size**: 306 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
// +build !go1.3

package quotedprintable

import "bytes"

var ch = make(chan *bytes.Buffer, 32)

func getBuffer() *bytes.Buffer {
	select {
	case buf := <-ch:
		return buf
	default:
	}
	return new(bytes.Buffer)
}

func putBuffer(buf *bytes.Buffer) {
	buf.Reset()
	select {
	case ch <- buf:
	default:
	}
}

```



## Overview

+build !go1.3

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: getBuffer, putBuffer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

