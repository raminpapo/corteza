# pool.go

## File Metadata
- **Path**: `server/vendor/github.com/json-iterator/go/pool.go`
- **Size**: 956 bytes
- **Language**: go
- **Lines**: 42

## Source Code

```go
package jsoniter

import (
	"io"
)

// IteratorPool a thread safe pool of iterators with same configuration
type IteratorPool interface {
	BorrowIterator(data []byte) *Iterator
	ReturnIterator(iter *Iterator)
}

// StreamPool a thread safe pool of streams with same configuration
type StreamPool interface {
	BorrowStream(writer io.Writer) *Stream
	ReturnStream(stream *Stream)
}

func (cfg *frozenConfig) BorrowStream(writer io.Writer) *Stream {
	stream := cfg.streamPool.Get().(*Stream)
	stream.Reset(writer)
	return stream
}

func (cfg *frozenConfig) ReturnStream(stream *Stream) {
	stream.out = nil
	stream.Error = nil
	stream.Attachment = nil
	cfg.streamPool.Put(stream)
}

func (cfg *frozenConfig) BorrowIterator(data []byte) *Iterator {
	iter := cfg.iteratorPool.Get().(*Iterator)
	iter.ResetBytes(data)
	return iter
}

func (cfg *frozenConfig) ReturnIterator(iter *Iterator) {
	iter.Error = nil
	iter.Attachment = nil
	cfg.iteratorPool.Put(iter)
}

```



## Overview

This is a go file.

This file contains 42 lines of go code.

## Detailed Analysis

**Types**: IteratorPool, StreamPool

**Functions**: BorrowStream, ReturnStream, BorrowIterator, ReturnIterator

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

