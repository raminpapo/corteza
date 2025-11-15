# term_unix_other.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/term/term_unix_other.go`
- **Size**: 324 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
// Copyright 2021 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build aix || linux || solaris || zos

package term

import "golang.org/x/sys/unix"

const ioctlReadTermios = unix.TCGETS
const ioctlWriteTermios = unix.TCSETS

```



## Overview

Copyright 2021 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build aix || linux || solaris || zos

This file contains 12 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

