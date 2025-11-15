# pwd_go15_plan9.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/plan9/pwd_go15_plan9.go`
- **Size**: 373 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
// Copyright 2015 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build go1.5

package plan9

import "syscall"

func fixwd() {
	syscall.Fixwd()
}

func Getwd() (wd string, err error) {
	return syscall.Getwd()
}

func Chdir(path string) error {
	return syscall.Chdir(path)
}

```



## Overview

Copyright 2015 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build go1.5

This file contains 21 lines of go code.

## Detailed Analysis

**Functions**: fixwd, Getwd, Chdir

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

