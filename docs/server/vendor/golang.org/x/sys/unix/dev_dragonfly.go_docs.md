# dev_dragonfly.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/dev_dragonfly.go`
- **Size**: 1,030 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
// Copyright 2017 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

// Functions to access/create device major and minor numbers matching the
// encoding used in Dragonfly's sys/types.h header.
//
// The information below is extracted and adapted from sys/types.h:
//
// Minor gives a cookie instead of an index since in order to avoid changing the
// meanings of bits 0-15 or wasting time and space shifting bits 16-31 for
// devices that don't use them.

package unix

// Major returns the major component of a DragonFlyBSD device number.
func Major(dev uint64) uint32 {
	return uint32((dev >> 8) & 0xff)
}

// Minor returns the minor component of a DragonFlyBSD device number.
func Minor(dev uint64) uint32 {
	return uint32(dev & 0xffff00ff)
}

// Mkdev returns a DragonFlyBSD device number generated from the given major and
// minor components.
func Mkdev(major, minor uint32) uint64 {
	return (uint64(major) << 8) | uint64(minor)
}

```



## Overview

Copyright 2017 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
Functions to access/create device major and minor numbers matching the
encoding used in Dragonfly's sys/types.h header.

The information below is extracted and adapted from sys/types.h:

Minor gives a cookie instead of an index since in order to avoid changing the
meanings of bits 0-15 or wasting time and space shifting bits 16-31 for
devices that don't use them.
Major returns the major component of a DragonFlyBSD device number.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: Major, Minor, Mkdev

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

