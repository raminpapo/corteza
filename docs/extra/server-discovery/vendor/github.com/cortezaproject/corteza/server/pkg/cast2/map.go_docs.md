# map.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cast2/map.go`
- **Size**: 543 bytes
- **Language**: go
- **Lines**: 32

## Source Code

```go
package cast2

import (
	"encoding/json"
	"fmt"
	"github.com/modern-go/reflect2"
)

// Meta casts a value to a map[string]any
func Meta(in any, out *map[string]any) (err error) {
	if reflect2.IsNil(in) {
		*out = nil
		return nil
	}

	switch aux := in.(type) {
	case []byte:
		err = json.Unmarshal(aux, out)
	case string:
		err = json.Unmarshal([]byte(aux), out)
	case map[string]any:
		*out = aux
	default:
		err = fmt.Errorf("unsupported type: %T", in)
	}

	if err == nil {
		return
	}

	return fmt.Errorf("can not cast to Meta: %w", err)
}

```



## Overview

This is a go file.

This file contains 32 lines of go code.

## Detailed Analysis

**Functions**: Meta

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

