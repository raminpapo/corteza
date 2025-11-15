# parsers.go

## File Metadata
- **Path**: `server/automation/types/parsers.go`
- **Size**: 762 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package types

import (
	"encoding/json"
	"github.com/cortezaproject/corteza/server/pkg/expr"
)

func ParseWorkflowVariables(ss []string) (p *expr.Vars, err error) {
	p = &expr.Vars{}
	return p, parseStringsInput(ss, &p)
}

func ParseWorkflowMeta(ss []string) (p *WorkflowMeta, err error) {
	p = &WorkflowMeta{}
	return p, parseStringsInput(ss, p)
}

func ParseWorkflowStepSet(ss []string) (p WorkflowStepSet, err error) {
	p = WorkflowStepSet{}
	return p, parseStringsInput(ss, &p)
}

func ParseWorkflowPathSet(ss []string) (p WorkflowPathSet, err error) {
	p = WorkflowPathSet{}
	return p, parseStringsInput(ss, &p)
}

func parseStringsInput(ss []string, p interface{}) (err error) {
	if len(ss) == 0 {
		return
	}

	return json.Unmarshal([]byte(ss[0]), &p)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: ParseWorkflowVariables, ParseWorkflowMeta, ParseWorkflowStepSet, ParseWorkflowPathSet, parseStringsInput

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

