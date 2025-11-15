# lookpath.go

## File Metadata
- **Path**: `server/vendor/github.com/cli/safeexec/lookpath.go`
- **Size**: 263 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
//go:build !windows && go1.19
// +build !windows,go1.19

package safeexec

import (
	"errors"
	"os/exec"
)

func LookPath(file string) (string, error) {
	path, err := exec.LookPath(file)
	if errors.Is(err, exec.ErrDot) {
		return path, nil
	}
	return path, err
}

```



## Overview

go:build !windows && go1.19
+build !windows,go1.19

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: LookPath

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

