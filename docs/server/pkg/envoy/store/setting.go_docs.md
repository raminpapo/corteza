# setting.go

## File Metadata
- **Path**: `server/pkg/envoy/store/setting.go`
- **Size**: 266 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	setting struct {
		cfg *EncoderConfig

		res *resource.Setting
		st  *types.SettingValue

		ux *userIndex
	}
)

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

