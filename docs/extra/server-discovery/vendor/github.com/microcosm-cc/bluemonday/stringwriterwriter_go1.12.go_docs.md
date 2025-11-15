# stringwriterwriter_go1.12.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/microcosm-cc/bluemonday/stringwriterwriter_go1.12.go`
- **Size**: 135 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
//go:build go1.12
// +build go1.12

package bluemonday

import "io"

type stringWriterWriter interface {
	io.Writer
	io.StringWriter
}

```



## Overview

go:build go1.12
+build go1.12

This file contains 11 lines of go code.

## Detailed Analysis

**Types**: stringWriterWriter

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

