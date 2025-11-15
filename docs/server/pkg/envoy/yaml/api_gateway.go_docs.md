# api_gateway.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/api_gateway.go`
- **Size**: 726 bytes
- **Language**: go
- **Lines**: 39

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	apiGateway struct {
		res     *types.ApigwRoute
		filters apiGwFilterSet

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac rbacRuleSet
	}
	apiGatewaySet []*apiGateway

	apiGwFilter struct {
		res *types.ApigwFilter

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}
	apiGwFilterSet []*apiGwFilter
)

func (nn apiGatewaySet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.encoderConfig = cfg
	}
}

```



## Overview

This is a go file.

This file contains 39 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

