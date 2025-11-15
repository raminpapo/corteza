# logger_other.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/logger/logger_other.go`
- **Size**: 295 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
//go:build !darwin && !linux && !windows
// +build !darwin,!linux,!windows

package logger

import "os"

const SupportsColorEscapes = false

func GetTerminalInfo(*os.File) TerminalInfo {
	return TerminalInfo{}
}

func writeStringWithColor(file *os.File, text string) {
	file.WriteString(text)
}

```



## Overview

go:build !darwin && !linux && !windows
+build !darwin,!linux,!windows

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: GetTerminalInfo, writeStringWithColor

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

