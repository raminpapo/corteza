# integer.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cast2/integer.go`
- **Size**: 433 bytes
- **Language**: go
- **Lines**: 33

## Source Code

```go
package cast2

import "github.com/spf13/cast"

func Uint64(in any, out *uint64) error {
	aux, err := cast.ToUint64E(in)
	if err != nil {
		return err
	}

	*out = aux
	return nil
}

func Uint(in any, out *uint) error {
	aux, err := cast.ToUintE(in)
	if err != nil {
		return err
	}

	*out = aux
	return nil
}

func Int(in any, out *int) error {
	aux, err := cast.ToIntE(in)
	if err != nil {
		return err
	}

	*out = aux
	return nil
}

```



## Overview

This is a go file.

This file contains 33 lines of go code.

## Detailed Analysis

**Functions**: Uint64, Uint, Int

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

