# string.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cast2/string.go`
- **Size**: 180 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package cast2

import "github.com/spf13/cast"

func String(in any, out *string) error {
	aux, err := cast.ToStringE(in)
	if err != nil {
		return err
	}

	*out = aux
	return nil
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: String

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

