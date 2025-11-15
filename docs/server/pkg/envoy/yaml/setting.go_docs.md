# setting.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/setting.go`
- **Size**: 350 bytes
- **Language**: go
- **Lines**: 19

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	setting struct {
		res *types.SettingValue
		ts  *resource.Timestamps
		us  *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}

	settingSet []*setting
)

```



## Overview

This is a go file.

This file contains 19 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

- Test: [setting_test.go](./setting_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

