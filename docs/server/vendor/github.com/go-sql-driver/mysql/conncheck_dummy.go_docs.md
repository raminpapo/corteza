# conncheck_dummy.go

## File Metadata
- **Path**: `server/vendor/github.com/go-sql-driver/mysql/conncheck_dummy.go`
- **Size**: 505 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
// Go MySQL Driver - A MySQL-Driver for Go's database/sql package
//
// Copyright 2019 The Go-MySQL-Driver Authors. All rights reserved.
//
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this file,
// You can obtain one at http://mozilla.org/MPL/2.0/.

// +build !linux,!darwin,!dragonfly,!freebsd,!netbsd,!openbsd,!solaris,!illumos

package mysql

import "net"

func connCheck(conn net.Conn) error {
	return nil
}

```



## Overview

Go MySQL Driver - A MySQL-Driver for Go's database/sql package

Copyright 2019 The Go-MySQL-Driver Authors. All rights reserved.

This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this file,
You can obtain one at http://mozilla.org/MPL/2.0/.
+build !linux,!darwin,!dragonfly,!freebsd,!netbsd,!openbsd,!solaris,!illumos

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: connCheck

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

