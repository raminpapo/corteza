# cpu_gccgo_s390x.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/sys/cpu/cpu_gccgo_s390x.go`
- **Size**: 1,029 bytes
- **Language**: go
- **Lines**: 22

## Source Code

```go
// Copyright 2019 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build gccgo

package cpu

// haveAsmFunctions reports whether the other functions in this file can
// be safely called.
func haveAsmFunctions() bool { return false }

// TODO(mundaym): the following feature detection functions are currently
// stubs. See https://golang.org/cl/162887 for how to fix this.
// They are likely to be expensive to call so the results should be cached.
func stfle() facilityList     { panic("not implemented for gccgo") }
func kmQuery() queryResult    { panic("not implemented for gccgo") }
func kmcQuery() queryResult   { panic("not implemented for gccgo") }
func kmctrQuery() queryResult { panic("not implemented for gccgo") }
func kmaQuery() queryResult   { panic("not implemented for gccgo") }
func kimdQuery() queryResult  { panic("not implemented for gccgo") }
func klmdQuery() queryResult  { panic("not implemented for gccgo") }

```



## Overview

Copyright 2019 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build gccgo
haveAsmFunctions reports whether the other functions in this file can
be safely called.

This file contains 22 lines of go code.

## Detailed Analysis

**Functions**: haveAsmFunctions, stfle, kmQuery, kmcQuery, kmctrQuery, kmaQuery, kimdQuery, klmdQuery

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

