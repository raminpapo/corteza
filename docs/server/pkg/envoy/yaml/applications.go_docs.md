# applications.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/applications.go`
- **Size**: 498 bytes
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
	application struct {
		res *types.Application
		ts  *resource.Timestamps
		us  *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac rbacRuleSet
	}
	applicationSet []*application
)

func (nn applicationSet) configureEncoder(cfg *EncoderConfig) {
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

- Test: [applications_test.go](./applications_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

