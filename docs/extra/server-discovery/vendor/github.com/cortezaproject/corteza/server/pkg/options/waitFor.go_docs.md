# waitFor.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/waitFor.go`
- **Size**: 235 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
package options

import (
	"strings"
)

// Parses hosts and return slice of strings, one per host
func (o WaitForOpt) GetServices() []string {
	if len(o.Services) == 0 {
		return []string{}
	}

	return strings.Split(o.Services, " ")
}

```



## Overview

This is a go file.

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: GetServices

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

