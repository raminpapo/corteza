# json.go

## File Metadata
- **Path**: `server/tests/helpers/json.go`
- **Size**: 166 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
package helpers

import "encoding/json"

func JSON(i interface{}) string {
	if b, err := json.Marshal(i); err != nil {
		panic(err)
	} else {
		return string(b)
	}
}

```



## Overview

This is a go file.

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: JSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

