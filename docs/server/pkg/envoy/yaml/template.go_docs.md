# template.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/template.go`
- **Size**: 483 bytes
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
	template struct {
		res *types.Template
		ts  *resource.Timestamps
		us  *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac rbacRuleSet
	}
	templateSet []*template
)

func (nn templateSet) configureEncoder(cfg *EncoderConfig) {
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

No related files found.

## Usage & Examples

No usage examples found in source.

