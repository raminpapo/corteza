# aliases.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/windows/aliases.go`
- **Size**: 290 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2018 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build windows && go1.9

package windows

import "syscall"

type Errno = syscall.Errno
type SysProcAttr = syscall.SysProcAttr

```



## Overview

Copyright 2018 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build windows && go1.9

This file contains 12 lines of go code.

## Detailed Analysis

**Types**: Errno, SysProcAttr

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

