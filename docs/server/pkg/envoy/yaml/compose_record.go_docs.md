# compose_record.go

## File Metadata
- **Path**: `server/pkg/envoy/yaml/compose_record.go`
- **Size**: 610 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package yaml

import (
	"github.com/cortezaproject/corteza/server/compose/types"
	"github.com/cortezaproject/corteza/server/pkg/envoy/resource"
)

type (
	composeRecord struct {
		id     string
		values map[string]string
		ts     *resource.Timestamps
		us     *resource.Userstamps
		config *resource.EnvoyConfig

		cfg *EncoderConfig

		refModule    string
		refNamespace string

		rbac rbacRuleSet
	}
	composeRecordSet []*composeRecord

	composeRecordValues struct {
		rvs types.RecordValueSet
	}
)

func (nn composeRecordSet) configureEncoder(cfg *EncoderConfig) {
	for _, n := range nn {
		n.cfg = cfg
	}
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: configureEncoder

## Related Files

- Test: [compose_record_test.go](./compose_record_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

