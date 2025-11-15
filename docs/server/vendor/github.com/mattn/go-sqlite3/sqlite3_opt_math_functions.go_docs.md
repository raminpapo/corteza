# sqlite3_opt_math_functions.go

## File Metadata
- **Path**: `server/vendor/github.com/mattn/go-sqlite3/sqlite3_opt_math_functions.go`
- **Size**: 334 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
// Copyright (C) 2022 Yasuhiro Matsumoto <mattn.jp@gmail.com>.
//
// Use of this source code is governed by an MIT-style
// license that can be found in the LICENSE file.

//go:build sqlite_math_functions
// +build sqlite_math_functions

package sqlite3

/*
#cgo CFLAGS: -DSQLITE_ENABLE_MATH_FUNCTIONS
#cgo LDFLAGS: -lm
*/
import "C"

```



## Overview

Copyright (C) 2022 Yasuhiro Matsumoto <mattn.jp@gmail.com>.

Use of this source code is governed by an MIT-style
license that can be found in the LICENSE file.
go:build sqlite_math_functions
+build sqlite_math_functions

cgo CFLAGS: -DSQLITE_ENABLE_MATH_FUNCTIONS
cgo LDFLAGS: -lm

This file contains 15 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

