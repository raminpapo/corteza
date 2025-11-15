# registry.go

## File Metadata
- **Path**: `server/vendor/github.com/golang-sql/sqlexp/registry.go`
- **Size**: 367 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright 2017 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

package sqlexp

import (
	"database/sql/driver"
)

var internalDrivers = map[string]driver.Driver{
	"*mssql.MssqlDriver": mssql{},
	"*pq.Driver":         postgresql{},
	"*stdlib.Driver":     postgresql{},
}

```



## Overview

Copyright 2017 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

