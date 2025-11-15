# json.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/sql/json.go`
- **Size**: 392 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package sql

import (
	"encoding/json"
	"fmt"
)

func ParseJSON(raw any, dest any) error {
	var (
		data []byte
	)

	if b, ok := raw.([]byte); ok {
		data = b
	} else if s, ok := raw.(string); ok {
		data = []byte(s)
	} else if raw == nil {
		return nil
	}

	if err := json.Unmarshal(data, dest); err != nil {
		return fmt.Errorf("can not scan JSON into %T: %w", dest, err)
	}

	return nil
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: ParseJSON

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

