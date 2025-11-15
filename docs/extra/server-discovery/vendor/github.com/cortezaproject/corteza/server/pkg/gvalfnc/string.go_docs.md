# string.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/gvalfnc/string.go`
- **Size**: 239 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package gvalfnc

import (
	"strings"

	"github.com/spf13/cast"
)

// @todo
func ConcatStrings(parts ...any) (string, error) {
	pp, err := cast.ToStringSliceE(parts)
	if err != nil {
		return "", err
	}

	return strings.Join(pp, ""), nil
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: ConcatStrings

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

