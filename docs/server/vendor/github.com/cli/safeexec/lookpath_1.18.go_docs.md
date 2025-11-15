# lookpath_1.18.go

## File Metadata
- **Path**: `server/vendor/github.com/cli/safeexec/lookpath_1.18.go`
- **Size**: 170 bytes
- **Language**: go
- **Lines**: 10

## Source Code

```go
//go:build !windows && !go1.19
// +build !windows,!go1.19

package safeexec

import "os/exec"

func LookPath(file string) (string, error) {
	return exec.LookPath(file)
}

```



## Overview

go:build !windows && !go1.19
+build !windows,!go1.19

This file contains 10 lines of go code.

## Detailed Analysis

**Functions**: LookPath

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

