# func.go

## File Metadata
- **Path**: `server/pkg/jsenv/func.go`
- **Size**: 313 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
package jsenv

import (
	"fmt"

	"github.com/dop251/goja"
)

type (
	Fn struct {
		f goja.Callable
	}
)

func (f Fn) Exec(i ...goja.Value) (interface{}, error) {
	ret, err := f.f(goja.Undefined(), i...)

	if err != nil {
		return nil, fmt.Errorf("could not run function: %s", err)
	}

	return ret.Export(), nil
}

```



## Overview

This is a go file.

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: Exec

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

