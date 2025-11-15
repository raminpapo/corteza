# dev_aix_ppc.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/dev_aix_ppc.go`
- **Size**: 739 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix && ppc

// Functions to access/create device major and minor numbers matching the
// encoding used by AIX.

package unix

// Major returns the major component of a Linux device number.
func Major(dev uint64) uint32 {
	return uint32((dev >> 16) & 0xffff)
}

// Minor returns the minor component of a Linux device number.
func Minor(dev uint64) uint32 {
	return uint32(dev & 0xffff)
}

// Mkdev returns a Linux device number generated from the given major and minor
// components.
func Mkdev(major, minor uint32) uint64 {
	return uint64(((major) << 16) | (minor))
}

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix && ppc
Functions to access/create device major and minor numbers matching the
encoding used by AIX.
Major returns the major component of a Linux device number.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: Major, Minor, Mkdev

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

