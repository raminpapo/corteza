# result.go

## File Metadata
- **Path**: `server/vendor/github.com/go-sql-driver/mysql/result.go`
- **Size**: 600 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// Go MySQL Driver - A MySQL-Driver for Go's database/sql package
//
// Copyright 2012 The Go-MySQL-Driver Authors. All rights reserved.
//
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this file,
// You can obtain one at http://mozilla.org/MPL/2.0/.

package mysql

type mysqlResult struct {
	affectedRows int64
	insertId     int64
}

func (res *mysqlResult) LastInsertId() (int64, error) {
	return res.insertId, nil
}

func (res *mysqlResult) RowsAffected() (int64, error) {
	return res.affectedRows, nil
}

```



## Overview

Go MySQL Driver - A MySQL-Driver for Go's database/sql package

Copyright 2012 The Go-MySQL-Driver Authors. All rights reserved.

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this file,
You can obtain one at http://mozilla.org/MPL/2.0/.

This file contains 22 lines of go code.

## Detailed Analysis

**Types**: mysqlResult

**Functions**: LastInsertId, RowsAffected

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

