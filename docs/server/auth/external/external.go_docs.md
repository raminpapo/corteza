# external.go

## File Metadata
- **Path**: `server/auth/external/external.go`
- **Size**: 304 bytes
- **Language**: go
- **Lines**: 15

## Source Code

```go
package external

import (
	"github.com/gorilla/sessions"
	"github.com/markbates/goth/gothic"
)

const (
	OIDC_PROVIDER_PREFIX = "openid-connect." // must match const in "github.com/cortezaproject/corteza/server/system/types" app_settings.go

)

func Init(store sessions.Store) {
	gothic.Store = store
}

```



## Overview

This is a go file.

This file contains 15 lines of go code.

## Detailed Analysis

**Functions**: Init

## Related Files

- Test: [external_test.go](./external_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

