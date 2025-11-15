# stringwriterwriter_ltgo1.12.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/microcosm-cc/bluemonday/stringwriterwriter_ltgo1.12.go`
- **Size**: 224 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
//go:build go1.1 && !go1.12
// +build go1.1,!go1.12

package bluemonday

import "io"

type stringWriterWriter interface {
	io.Writer
	StringWriter
}

type StringWriter interface {
	WriteString(s string) (n int, err error)
}

```



## Overview

go:build go1.1 && !go1.12
+build go1.1,!go1.12

This file contains 15 lines of go code.

## Detailed Analysis

**Types**: stringWriterWriter, StringWriter

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

