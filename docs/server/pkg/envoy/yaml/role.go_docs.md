# role.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/role.go`
- **Size**: 461 bytes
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
	role struct {
		res *types.Role
		ts  *resource.Timestamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		// module's RBAC rules
		rbac rbacRuleSet
	}
	roleSet []*role
)

func (nn roleSet) configureEncoder(cfg *EncoderConfig) {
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

- Test: [role_test.go](./role_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

