# common.go

## File Metadata
- **Path**: `server/vendor/github.com/dop251/goja/ftoa/internal/fast/common.go`
- **Size**: 334 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
/*
Package fast contains code ported from V8 (https://github.com/v8/v8/blob/master/src/numbers/fast-dtoa.cc)

See LICENSE_V8 for the original copyright message and disclaimer.
*/
package fast

import "errors"

var (
	dcheckFailure = errors.New("DCHECK assertion failed")
)

func _DCHECK(f bool) {
	if !f {
		panic(dcheckFailure)
	}
}

```



## Overview



This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: _DCHECK

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

