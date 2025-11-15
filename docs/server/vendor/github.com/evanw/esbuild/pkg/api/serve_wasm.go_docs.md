# serve_wasm.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/pkg/api/serve_wasm.go`
- **Size**: 337 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
//go:build js && wasm
// +build js,wasm

package api

import "fmt"

// Remove the serve API in the WebAssembly build. This removes 2.7mb of stuff.

func serveImpl(serveOptions ServeOptions, buildOptions BuildOptions) (ServeResult, error) {
	return ServeResult{}, fmt.Errorf("The \"serve\" API is not supported when using WebAssembly")
}

```



## Overview

go:build js && wasm
+build js,wasm
Remove the serve API in the WebAssembly build. This removes 2.7mb of stuff.

This file contains 12 lines of go code.

## Detailed Analysis

**Functions**: serveImpl

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

