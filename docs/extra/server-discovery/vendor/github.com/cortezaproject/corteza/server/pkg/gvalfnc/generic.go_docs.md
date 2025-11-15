# generic.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/gvalfnc/generic.go`
- **Size**: 340 bytes
- **Language**: go
- **Lines**: 20

## Source Code

```go
package gvalfnc

import (
	"github.com/modern-go/reflect2"
	"github.com/spf13/cast"
)

func IsNil(i any) bool {
	return reflect2.IsNil(i)
}

func CastFloat(i any) (float64, error) {
	return cast.ToFloat64E(i)
}
func CastInt(i any) (int, error) {
	return cast.ToIntE(i)
}
func CastString(i any) (string, error) {
	return cast.ToStringE(i)
}

```



## Overview

This is a go file.

This file contains 20 lines of go code.

## Detailed Analysis

**Functions**: IsNil, CastFloat, CastInt, CastString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

