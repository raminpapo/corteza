# bitset.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/helpers/bitset.go`
- **Size**: 491 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package helpers

import "bytes"

type BitSet struct {
	entries []byte
}

func NewBitSet(bitCount uint) BitSet {
	return BitSet{make([]byte, (bitCount+7)/8)}
}

func (bs BitSet) HasBit(bit uint) bool {
	return (bs.entries[bit/8] & (1 << (bit & 7))) != 0
}

func (bs BitSet) SetBit(bit uint) {
	bs.entries[bit/8] |= 1 << (bit & 7)
}

func (bs BitSet) Equals(other BitSet) bool {
	return bytes.Equal(bs.entries, other.entries)
}

func (bs BitSet) String() string {
	return string(bs.entries)
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Types**: BitSet

**Functions**: NewBitSet, HasBit, SetBit, Equals, String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

