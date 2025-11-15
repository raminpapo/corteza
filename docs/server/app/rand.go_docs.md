# rand.go

## File Metadata
- **Path**: `server/app/rand.go`
- **Size**: 242 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package app

import (
	cr "crypto/rand"
	"encoding/binary"
	"math/rand"
)

func init() {
	// seed some randomness
	var b [8]byte
	if _, err := cr.Read(b[:]); err != nil {
		panic(err)
	}

	rand.Seed(int64(binary.LittleEndian.Uint64(b[:])))
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

