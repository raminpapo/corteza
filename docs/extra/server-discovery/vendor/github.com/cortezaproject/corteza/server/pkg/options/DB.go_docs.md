# DB.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/DB.go`
- **Size**: 290 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package options

import (
	"strings"
)

func (o *DBOpt) Cleanup() {
	if o.DSN != "" && !strings.Contains(o.DSN, "://") {
		// Make sure DSN is compatible with new requirements
		o.DSN = "mysql://" + o.DSN
	}
}

func (o DBOpt) IsSQLite() bool {
	return strings.HasPrefix(o.DSN, "sqlite3")
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: Cleanup, IsSQLite

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

