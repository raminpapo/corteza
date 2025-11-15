# bidirule10.0.0.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/text/secure/bidirule/bidirule10.0.0.go`
- **Size**: 323 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
// Copyright 2016 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build go1.10

package bidirule

func (t *Transformer) isFinal() bool {
	return t.state == ruleLTRFinal || t.state == ruleRTLFinal || t.state == ruleInitial
}

```



## Overview

Copyright 2016 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build go1.10

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: isFinal

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

