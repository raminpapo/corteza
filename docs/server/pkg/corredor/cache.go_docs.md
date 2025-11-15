# cache.go

## File Metadata
- **Path**: `server/pkg/corredor/cache.go`
- **Size**: 453 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
package corredor

import (
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	userLookupCache struct {
		err  error
		user *types.User
	}

	userLookupCacheMap map[string]userLookupCache
)

func (m userLookupCacheMap) lookup(key string, lookup func() (*types.User, error)) (*types.User, error) {
	if c, ok := m[key]; ok {
		return c.user, c.err
	}

	c := userLookupCache{}
	c.user, c.err = lookup()

	m[key] = c

	return c.user, c.err
}

```



## Overview

This is a go file.

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: lookup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

