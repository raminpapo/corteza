# logger_darwin.go

## File Metadata
- **Path**: `server/vendor/github.com/evanw/esbuild/internal/logger/logger_darwin.go`
- **Size**: 664 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
//go:build darwin
// +build darwin

package logger

import (
	"os"

	"golang.org/x/sys/unix"
)

const SupportsColorEscapes = true

func GetTerminalInfo(file *os.File) (info TerminalInfo) {
	fd := file.Fd()

	// Is this file descriptor a terminal?
	if _, err := unix.IoctlGetTermios(int(fd), unix.TIOCGETA); err == nil {
		info.IsTTY = true
		info.UseColorEscapes = !hasNoColorEnvironmentVariable()

		// Get the width of the window
		if w, err := unix.IoctlGetWinsize(int(fd), unix.TIOCGWINSZ); err == nil {
			info.Width = int(w.Col)
			info.Height = int(w.Row)
		}
	}

	return
}

func writeStringWithColor(file *os.File, text string) {
	file.WriteString(text)
}

```



## Overview

go:build darwin
+build darwin

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: GetTerminalInfo, writeStringWithColor

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

