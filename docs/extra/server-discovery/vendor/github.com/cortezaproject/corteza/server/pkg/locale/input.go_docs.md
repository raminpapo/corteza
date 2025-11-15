# input.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/locale/input.go`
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

No related files found.

## Usage & Examples

No usage examples found in source.

