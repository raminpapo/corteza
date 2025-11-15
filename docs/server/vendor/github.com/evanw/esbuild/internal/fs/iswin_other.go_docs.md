# iswin_other.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/fs/iswin_other.go`
- **Size**: 135 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
//go:build (!js || !wasm) && !windows
// +build !js !wasm
// +build !windows

package fs

func CheckIfWindows() bool {
	return false
}

```



## Overview

go:build (!js || !wasm) && !windows
+build !js !wasm
+build !windows

This file contains 9 lines of go code.

## Detailed Analysis

**Functions**: CheckIfWindows

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

