# report.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/report.go`
- **Size**: 906 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	report struct {
		res     *types.Report
		sources reportSourceSet
		blocks  reportBlockSet

		ts *resource.Timestamps
		us *resource.Userstamps

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		rbac   rbacRuleSet
		locale resourceTranslationSet
	}
	reportSet []*report

	reportSource struct {
		res *types.ReportDataSource

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig
	}
	reportSourceSet []*reportSource

	reportBlock struct {
		res *types.ReportBlock

		envoyConfig   *resource.EnvoyConfig
		encoderConfig *EncoderConfig

		locale resourceTranslationSet
	}
	reportBlockSet []*reportBlock
)

func (nn reportSet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.encoderConfig = cfg
	}
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

