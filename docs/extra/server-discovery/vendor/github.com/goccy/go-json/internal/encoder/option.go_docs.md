# option.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/goccy/go-json/internal/encoder/option.go`
- **Size**: 751 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package encoder

import (
	"context"
	"io"
)

type OptionFlag uint8

const (
	HTMLEscapeOption OptionFlag = 1 << iota
	IndentOption
	UnorderedMapOption
	DebugOption
	ColorizeOption
	ContextOption
	NormalizeUTF8Option
	FieldQueryOption
)

type Option struct {
	Flag        OptionFlag
	ColorScheme *ColorScheme
	Context     context.Context
	DebugOut    io.Writer
	DebugDOTOut io.WriteCloser
}

type EncodeFormat struct {
	Header string
	Footer string
}

type EncodeFormatScheme struct {
	Int       EncodeFormat
	Uint      EncodeFormat
	Float     EncodeFormat
	Bool      EncodeFormat
	String    EncodeFormat
	Binary    EncodeFormat
	ObjectKey EncodeFormat
	Null      EncodeFormat
}

type (
	ColorScheme = EncodeFormatScheme
	ColorFormat = EncodeFormat
)

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Types**: OptionFlag, Option, EncodeFormat, EncodeFormatScheme

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

