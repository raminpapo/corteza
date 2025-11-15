# api_gateway_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/api_gateway_unmarshal.go`
- **Size**: 653 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newAPIGateway(gwr *types.ApigwRoute, ff types.ApigwFilterSet, ux *userIndex) *apiGateway {
	return &apiGateway{
		gwr: gwr,
		ff:  ff,

		ux: ux,
	}
}

func (awf *apiGateway) MarshalEnvoy() ([]resource.Interface, error) {
	rs := resource.NewAPIGateway(awf.gwr)
	syncUserStamps(rs.Userstamps(), awf.ux)

	for _, f := range awf.ff {
		rt := rs.AddGatewayFilter(f)
		syncUserStamps(rt.Userstamps(), awf.ux)
	}

	return envoy.CollectNodes(
		rs,
	)
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: newAPIGateway, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

