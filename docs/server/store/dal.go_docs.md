# dal.go

## File Metadata
- **Path**: `server/store/dal.go`
- **Size**: 315 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
package store

import "github.com/cortezaproject/corteza/server/pkg/dal"

// DAL uses given store as DAL connection
//
// This is mainly used to wrap primary store connection with DAL connection wrap
// and use it to interact with records in a primary DB
func DAL(s Storer) dal.Connection {
	return s.ToDalConn()
}

```



## Overview

DAL uses given store as DAL connection

This is mainly used to wrap primary store connection with DAL connection wrap
and use it to interact with records in a primary DB

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: DAL

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

