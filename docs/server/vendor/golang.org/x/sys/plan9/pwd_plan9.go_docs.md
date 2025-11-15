# pwd_plan9.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/plan9/pwd_plan9.go`
- **Size**: 413 bytes
- **Language**: go
- **Lines**: 23

## Source Code

```go
// Copyright 2015 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !go1.5

package plan9

func fixwd() {
}

func Getwd() (wd string, err error) {
	fd, err := open(".", O_RDONLY)
	if err != nil {
		return "", err
	}
	defer Close(fd)
	return Fd2path(fd)
}

func Chdir(path string) error {
	return chdir(path)
}

```



## Overview

Copyright 2015 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !go1.5

This file contains 23 lines of go code.

## Detailed Analysis

**Functions**: fixwd, Getwd, Chdir

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

