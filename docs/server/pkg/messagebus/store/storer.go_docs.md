# storer.go

## File Metadata
- **Path**: `server/pkg/messagebus/store/storer.go`
- **Size**: 185 bytes
- **Language**: go
- **Lines**: 12

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/messagebus/types"
)

type (
	Storer interface {
		SetStore(types.QueueStorer)
		GetStore() types.QueueStorer
	}
)

```



## Overview

This is a go file.

This file contains 12 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

