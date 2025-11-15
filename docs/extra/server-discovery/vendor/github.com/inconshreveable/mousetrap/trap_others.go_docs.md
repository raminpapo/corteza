# trap_others.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/inconshreveable/mousetrap/trap_others.go`
- **Size**: 483 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// +build !windows

package mousetrap

// StartedByExplorer returns true if the program was invoked by the user
// double-clicking on the executable from explorer.exe
//
// It is conservative and returns false if any of the internal calls fail.
// It does not guarantee that the program was run from a terminal. It only can tell you
// whether it was launched from explorer.exe
//
// On non-Windows platforms, it always returns false.
func StartedByExplorer() bool {
	return false
}

```



## Overview

+build !windows
StartedByExplorer returns true if the program was invoked by the user
double-clicking on the executable from explorer.exe

It is conservative and returns false if any of the internal calls fail.
It does not guarantee that the program was run from a terminal. It only can tell you
whether it was launched from explorer.exe

On non-Windows platforms, it always returns false.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: StartedByExplorer

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

