# util.go

## File Metadata
- **Path**: `server/vendor/github.com/crewjam/saml/samlsp/util.go`
- **Size**: 209 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package samlsp

import (
	"io"

	"github.com/crewjam/saml"
)

func randomBytes(n int) []byte {
	rv := make([]byte, n)

	if _, err := io.ReadFull(saml.RandReader, rv); err != nil {
		panic(err)
	}
	return rv
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: randomBytes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

