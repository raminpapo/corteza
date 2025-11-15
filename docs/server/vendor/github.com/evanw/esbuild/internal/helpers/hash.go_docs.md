# hash.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/helpers/hash.go`
- **Size**: 391 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package helpers

// From: http://boost.sourceforge.net/doc/html/boost/hash_combine.html
func HashCombine(seed uint32, hash uint32) uint32 {
	return seed ^ (hash + 0x9e3779b9 + (seed << 6) + (seed >> 2))
}

func HashCombineString(seed uint32, text string) uint32 {
	seed = HashCombine(seed, uint32(len(text)))
	for _, c := range text {
		seed = HashCombine(seed, uint32(c))
	}
	return seed
}

```



## Overview

From: http://boost.sourceforge.net/doc/html/boost/hash_combine.html

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: HashCombine, HashCombineString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

