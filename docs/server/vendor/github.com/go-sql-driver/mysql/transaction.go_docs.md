# transaction.go

## File Metadata
- **Path**: `server/vendor/github.com/go-sql-driver/mysql/transaction.go`
- **Size**: 729 bytes
- **Language**: go
- **Lines**: 31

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

type mysqlTx struct {
	mc *mysqlConn
}

func (tx *mysqlTx) Commit() (err error) {
	if tx.mc == nil || tx.mc.closed.IsSet() {
		return ErrInvalidConn
	}
	err = tx.mc.exec("COMMIT")
	tx.mc = nil
	return
}

func (tx *mysqlTx) Rollback() (err error) {
	if tx.mc == nil || tx.mc.closed.IsSet() {
		return ErrInvalidConn
	}
	err = tx.mc.exec("ROLLBACK")
	tx.mc = nil
	return
}

```



## Overview

Go MySQL Driver - A MySQL-Driver for Go's database/sql package

Copyright 2012 The Go-MySQL-Driver Authors. All rights reserved.

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this file,
You can obtain one at http://mozilla.org/MPL/2.0/.

This file contains 31 lines of go code.

## Detailed Analysis

**Types**: mysqlTx

**Functions**: Commit, Rollback

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

