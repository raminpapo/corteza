# fuzz.go

## File Metadata
- **Path**: `server/vendor/github.com/dlclark/regexp2/syntax/fuzz.go`
- **Size**: 294 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
// +build gofuzz

package syntax

// Fuzz is the input point for go-fuzz
func Fuzz(data []byte) int {
	sdata := string(data)
	tree, err := Parse(sdata, RegexOptions(0))
	if err != nil {
		return 0
	}

	// translate it to code
	_, err = Write(tree)
	if err != nil {
		panic(err)
	}

	return 1
}

```



## Overview

+build gofuzz
Fuzz is the input point for go-fuzz

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: Fuzz

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

