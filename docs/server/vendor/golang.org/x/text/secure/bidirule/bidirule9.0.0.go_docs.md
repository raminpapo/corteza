# bidirule9.0.0.go

## File Metadata
- **Path**: `server/vendor/golang.org/x/text/secure/bidirule/bidirule9.0.0.go`
- **Size**: 358 bytes
- **Language**: go
- **Lines**: 14

## Source Code

```go
// Copyright 2016 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.

//go:build !go1.10

package bidirule

func (t *Transformer) isFinal() bool {
	if !t.isRTL() {
		return true
	}
	return t.state == ruleLTRFinal || t.state == ruleRTLFinal || t.state == ruleInitial
}

```



## Overview

Copyright 2016 The Go Authors. All rights reserved.
Use of this source code is governed by a BSD-style
license that can be found in the LICENSE file.
go:build !go1.10

This file contains 14 lines of go code.

## Detailed Analysis

**Functions**: isFinal

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

