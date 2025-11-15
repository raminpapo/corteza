# main_test.go

## File Metadata
- **Path**: `server/pkg/str/main_test.go`
- **Size**: 292 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package str

import "math/rand"

var letterRunes = []rune("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890?*_Ž!$%&'()=?*")

func randStringRunes(n int) string {
	b := make([]rune, n)
	for i := range b {
		b[i] = letterRunes[rand.Intn(len(letterRunes))]
	}
	return string(b)
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: randStringRunes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

