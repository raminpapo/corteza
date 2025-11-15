# corredor.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/corredor.go`
- **Size**: 250 bytes
- **Language**: go
- **Lines**: 11

## Source Code

```go
package options

import (
	"path"
)

func (o *CorredorOpt) Cleanup() {
	o.TlsCertCA = path.Join(o.TlsCertPath, o.TlsCertCA)
	o.TlsCertPrivate = path.Join(o.TlsCertPath, o.TlsCertPrivate)
	o.TlsCertPublic = path.Join(o.TlsCertPath, o.TlsCertPublic)
}

```



## Overview

This is a go file.

This file contains 11 lines of go code.

## Detailed Analysis

**Functions**: Cleanup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

