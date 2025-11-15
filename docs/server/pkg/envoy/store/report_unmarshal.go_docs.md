# report_unmarshal.go

## File Metadata
- **Path**: `server/pkg/envoy/store/report_unmarshal.go`
- **Size**: 630 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package store

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

func newReport(wf *types.Report, ux *userIndex) *report {
	return &report{
		rp: wf,
		ss: wf.Sources,
		pp: wf.Blocks,

		ux: ux,
	}
}

func (awf *report) MarshalEnvoy() ([]resource.Interface, error) {
	rs := resource.NewReport(awf.rp)
	syncUserStamps(rs.Userstamps(), awf.ux)

	for _, s := range awf.ss {
		rs.AddReportSource(s)
	}

	for _, p := range awf.pp {
		rs.AddReportBlock(p)
	}

	return envoy.CollectNodes(
		rs,
	)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: newReport, MarshalEnvoy

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

