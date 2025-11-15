# compiler_norace.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/goccy/go-json/internal/encoder/compiler_norace.go`
- **Size**: 849 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
//go:build !race
// +build !race

package encoder

func CompileToGetCodeSet(ctx *RuntimeContext, typeptr uintptr) (*OpcodeSet, error) {
	if typeptr > typeAddr.MaxTypeAddr || typeptr < typeAddr.BaseTypeAddr {
		codeSet, err := compileToGetCodeSetSlowPath(typeptr)
		if err != nil {
			return nil, err
		}
		return getFilteredCodeSetIfNeeded(ctx, codeSet)
	}
	index := (typeptr - typeAddr.BaseTypeAddr) >> typeAddr.AddrShift
	if codeSet := cachedOpcodeSets[index]; codeSet != nil {
		filtered, err := getFilteredCodeSetIfNeeded(ctx, codeSet)
		if err != nil {
			return nil, err
		}
		return filtered, nil
	}
	codeSet, err := newCompiler().compile(typeptr)
	if err != nil {
		return nil, err
	}
	filtered, err := getFilteredCodeSetIfNeeded(ctx, codeSet)
	if err != nil {
		return nil, err
	}
	cachedOpcodeSets[index] = codeSet
	return filtered, nil
}

```



## Overview

go:build !race
+build !race

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: CompileToGetCodeSet

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

