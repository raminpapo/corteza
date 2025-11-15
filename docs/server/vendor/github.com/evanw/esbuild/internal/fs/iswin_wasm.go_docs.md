# iswin_wasm.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/fs/iswin_wasm.go`
- **Size**: 507 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
//go:build js && wasm
// +build js,wasm

package fs

import (
	"os"
)

var checkedIfWindows bool
var cachedIfWindows bool

func CheckIfWindows() bool {
	if !checkedIfWindows {
		checkedIfWindows = true

		// Hack: Assume that we're on Windows if we're running WebAssembly and
		// the "C:\\" directory exists. This is a workaround for a bug in Go's
		// WebAssembly support: https://github.com/golang/go/issues/43768.
		_, err := os.Stat("C:\\")
		cachedIfWindows = err == nil
	}

	return cachedIfWindows
}

```



## Overview

go:build js && wasm
+build js,wasm

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: CheckIfWindows

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

