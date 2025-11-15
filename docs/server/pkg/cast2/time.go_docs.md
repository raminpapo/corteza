# time.go

## File Metadata
- **Path**: `server/pkg/cast2/time.go`
- **Size**: 505 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package cast2

import (
	"github.com/modern-go/reflect2"
	"github.com/spf13/cast"
	"time"
)

func Time(in any, out *time.Time) error {
	if reflect2.IsNil(in) {
		if out != nil {
			*out = time.Time{}
		}

		return nil
	}

	aux, err := cast.ToTimeE(in)
	if err != nil {
		return err
	}

	*out = aux
	return nil
}

func TimePtr(in any, out **time.Time) error {
	if reflect2.IsNil(in) {
		*out = nil
		return nil
	}

	aux, err := cast.ToTimeE(in)
	if err != nil {
		return err
	}

	*out = &aux
	return nil
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: Time, TimePtr

## Related Files

- Test: [time_test.go](./time_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

