# fuzz.go

## File Metadata
- **Path**: `server/vendor/github.com/go-sql-driver/mysql/fuzz.go`
- **Size**: 533 bytes
- **Language**: go
- **Lines**: 24

## Source Code

```go
// Go MySQL Driver - A MySQL-Driver for Go's database/sql package.
//
// Copyright 2020 The Go-MySQL-Driver Authors. All rights reserved.
//
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this file,
// You can obtain one at http://mozilla.org/MPL/2.0/.

// +build gofuzz

package mysql

import (
	"database/sql"
)

func Fuzz(data []byte) int {
	db, err := sql.Open("mysql", string(data))
	if err != nil {
		return 0
	}
	db.Close()
	return 1
}

```



## Overview

Go MySQL Driver - A MySQL-Driver for Go's database/sql package.

Copyright 2020 The Go-MySQL-Driver Authors. All rights reserved.

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this file,
You can obtain one at http://mozilla.org/MPL/2.0/.
+build gofuzz

This file contains 24 lines of go code.

## Detailed Analysis

**Functions**: Fuzz

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

