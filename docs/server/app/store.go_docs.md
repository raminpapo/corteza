# store.go

## File Metadata
- **Path**: `server/app/store.go`
- **Size**: 394 bytes
- **Language**: go
- **Lines**: 9

## Source Code

```go
package app

// Registers all supported store backends
import (
	_ "github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers/mssql"
	_ "github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers/mysql"
	_ "github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers/postgres"
	_ "github.com/cortezaproject/corteza/server/store/adapters/rdbms/drivers/sqlite"
)

```



## Overview

Registers all supported store backends

This file contains 9 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

