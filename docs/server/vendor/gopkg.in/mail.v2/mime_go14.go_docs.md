# mime_go14.go

## File Metadata
- **Path**: `server/vendor/gopkg.in/mail.v2/mime_go14.go`
- **Size**: 443 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
// +build !go1.5

package mail

import "gopkg.in/alexcesaro/quotedprintable.v3"

var newQPWriter = quotedprintable.NewWriter

type mimeEncoder struct {
	quotedprintable.WordEncoder
}

var (
	bEncoding     = mimeEncoder{quotedprintable.BEncoding}
	qEncoding     = mimeEncoder{quotedprintable.QEncoding}
	lastIndexByte = func(s string, c byte) int {
		for i := len(s) - 1; i >= 0; i-- {

			if s[i] == c {
				return i
			}
		}
		return -1
	}
)

```



## Overview

+build !go1.5

This file contains 25 lines of go code.

## Detailed Analysis

**Types**: mimeEncoder

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

