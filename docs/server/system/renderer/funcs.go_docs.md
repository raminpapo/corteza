# funcs.go

## File Metadata
- **Path**: `server/system/renderer/funcs.go`
- **Size**: 192 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
package renderer

import "github.com/cortezaproject/corteza/server/pkg/valuestore"

func envGetter() func(k string) any {
	return func(k string) any {
		return valuestore.Global().Env(k)
	}
}

```



## Overview

This is a go file.

This file contains 9 lines of go code.

## Detailed Analysis

**Functions**: envGetter

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

