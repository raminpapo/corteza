# types.go

## File Metadata
- **Path**: `server/store/adapters/rdbms/ddl/types.go`
- **Size**: 353 bytes
- **Language**: go
- **Lines**: 18

## Source Code

```go
package ddl

import "strings"

func ParseColumnTypes(c *Column) (original, name string, meta []string) {
	original = strings.ToLower(c.Type.Name)

	pp := strings.Split(original, "(")
	name = pp[0]
	if len(pp) > 1 {
		meta = strings.Split(strings.TrimRight(pp[1], ")"), ",")
		for i, m := range meta {
			meta[i] = strings.TrimSpace(m)
		}
	}

	return
}

```



## Overview

This is a go file.

This file contains 18 lines of go code.

## Detailed Analysis

**Functions**: ParseColumnTypes

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

