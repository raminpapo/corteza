# error.go

## File Metadata
- **Path**: `server/pkg/y7s/error.go`
- **Size**: 235 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package y7s

// y7s (YAML Utils)

import (
	"fmt"
	"gopkg.in/yaml.v3"
)

func NodeErr(n *yaml.Node, format string, aa ...interface{}) error {
	format += " (%d:%d)"
	aa = append(aa, n.Line, n.Column)
	return fmt.Errorf(format, aa...)
}

```



## Overview

y7s (YAML Utils)

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: NodeErr

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

