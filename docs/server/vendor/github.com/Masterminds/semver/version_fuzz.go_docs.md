# version_fuzz.go

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/semver/version_fuzz.go`
- **Size**: 142 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
// +build gofuzz

package semver

func Fuzz(data []byte) int {
	if _, err := NewVersion(string(data)); err != nil {
		return 0
	}
	return 1
}

```



## Overview

+build gofuzz

This file contains 10 lines of go code.

## Detailed Analysis

**Functions**: Fuzz

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

