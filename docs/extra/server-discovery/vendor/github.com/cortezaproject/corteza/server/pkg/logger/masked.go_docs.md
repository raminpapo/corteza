# masked.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/logger/masked.go`
- **Size**: 672 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package logger

import (
	"fmt"
	"strings"

	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

// Mask is a passthrough for MaskIf
func Mask(key string, val interface{}) zap.Field {
	return MaskIf(key, val, true)
}

// MaskIf conditionally masks (replaces string with * of equal length input string/stringer
func MaskIf(key string, val interface{}, mask bool) zap.Field {
	var str string

	switch v := val.(type) {
	case fmt.Stringer:
		str = v.String()
	case string:
		str = v
	default:
		// empty string for other types
		str = ""
	}

	if mask {
		str = strings.Repeat("*", len(str))
	}

	return zap.Field{
		Key:    key,
		Type:   zapcore.StringType,
		String: str,
	}
}

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: Mask, MaskIf

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

