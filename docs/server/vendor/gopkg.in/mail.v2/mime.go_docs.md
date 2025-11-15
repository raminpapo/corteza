# mime.go

## File Metadata
- **Path**: `server/vendor/gopkg.in/mail.v2/mime.go`
- **Size**: 315 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
// +build go1.5

package mail

import (
	"mime"
	"mime/quotedprintable"
	"strings"
)

var newQPWriter = quotedprintable.NewWriter

type mimeEncoder struct {
	mime.WordEncoder
}

var (
	bEncoding     = mimeEncoder{mime.BEncoding}
	qEncoding     = mimeEncoder{mime.QEncoding}
	lastIndexByte = strings.LastIndexByte
)

```



## Overview

+build go1.5

This file contains 21 lines of go code.

## Detailed Analysis

**Types**: mimeEncoder

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

