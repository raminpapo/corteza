# user.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/user.go`
- **Size**: 457 bytes
- **Language**: go
- **Lines**: 26

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	user struct {
		res   *types.User
		ts    *resource.Timestamps
		roles []string

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac rbacRuleSet
	}
	userSet []*user
)

func (nn userSet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.encoderConfig = cfg
	}
}

```



## Overview

This is a go file.

This file contains 26 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder

## Related Files

- Test: [user_test.go](./user_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

