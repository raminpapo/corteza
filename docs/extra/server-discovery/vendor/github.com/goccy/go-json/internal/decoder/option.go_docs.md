# option.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/goccy/go-json/internal/decoder/option.go`
- **Size**: 221 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package decoder

import "context"

type OptionFlags uint8

const (
	FirstWinOption OptionFlags = 1 << iota
	ContextOption
	PathOption
)

type Option struct {
	Flags   OptionFlags
	Context context.Context
	Path    *Path
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Types**: OptionFlags, Option

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

