# boolean.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cast2/boolean.go`
- **Size**: 174 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package cast2

import "github.com/spf13/cast"

func Bool(in any, out *bool) error {
	aux, err := cast.ToBoolE(in)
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

**Functions**: Bool

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

