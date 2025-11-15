# syscall_linux_alarm.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/unix/syscall_linux_alarm.go`
- **Size**: 440 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2022 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build linux && (386 || amd64 || mips || mipsle || mips64 || mipsle || ppc64 || ppc64le || ppc || s390x || sparc64)

package unix

// SYS_ALARM is not defined on arm or riscv, but is available for other GOARCH
// values.

//sys	Alarm(seconds uint) (remaining uint, err error)

```



## Overview

Copyright 2022 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build linux && (386 || amd64 || mips || mipsle || mips64 || mipsle || ppc64 || ppc64le || ppc || s390x || sparc64)
SYS_ALARM is not defined on arm or riscv, but is available for other GOARCH
values.
sys	Alarm(seconds uint) (remaining uint, err error)

This file contains 12 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

