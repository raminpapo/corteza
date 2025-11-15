# input.go

## File Metadata
- **Path**: `server/pkg/locale/input.go`
- **Size**: 148 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
package locale

import (
	"github.com/cortezaproject/corteza/server/pkg/xss"
)

func SanitizeMessage(in string) string {
	return xss.RichText(in)
}

```



## Overview

This is a go file.

This file contains 9 lines of go code.

## Detailed Analysis

**Functions**: SanitizeMessage

## Related Files

- Test: [input_test.go](./input_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

