# syscall_solaris_amd64.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_solaris_amd64.go`
- **Size**: 593 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
// Copyright 2009 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build amd64 && solaris

package unix

func setTimespec(sec, nsec int64) Timespec {
	return Timespec{Sec: sec, Nsec: nsec}
}

func setTimeval(sec, usec int64) Timeval {
	return Timeval{Sec: sec, Usec: usec}
}

func (iov *Iovec) SetLen(length int) {
	iov.Len = uint64(length)
}

func (msghdr *Msghdr) SetIovlen(length int) {
	msghdr.Iovlen = int32(length)
}

func (cmsg *Cmsghdr) SetLen(length int) {
	cmsg.Len = uint32(length)
}

```



## Overview

Copyright 2009 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build amd64 && solaris

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: setTimespec, setTimeval, SetLen, SetIovlen, SetLen

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

