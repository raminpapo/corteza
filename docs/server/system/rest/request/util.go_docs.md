# util.go

## File Metadata
- **Path**: `server/system/rest/request/util.go`
- **Size**: 447 bytes
- **Language**: go
- **Lines**: 25

## Source Code

```go
package request

import (
	"encoding/json"
)

func parseMapStringInterface(ss []string) (map[string]interface{}, error) {
	if len(ss) == 0 {
		return nil, nil
	}

	out := make(map[string]interface{})

	return out, json.Unmarshal([]byte(ss[0]), out)
}

func parseMapStringString(ss []string) (map[string]string, error) {
	if len(ss) == 0 {
		return nil, nil
	}

	out := make(map[string]string, 8)

	return out, json.Unmarshal([]byte(ss[0]), out)
}

```



## Overview

This is a go file.

This file contains 25 lines of go code.

## Detailed Analysis

**Functions**: parseMapStringInterface, parseMapStringString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

