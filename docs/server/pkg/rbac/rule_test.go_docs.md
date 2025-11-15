# rule_test.go

## File Metadata
- **Path**: `server/pkg/rbac/rule_test.go`
- **Size**: 1,101 bytes
- **Language**: go
- **Lines**: 54

## Source Code

```go
package rbac

import (
	"sort"
	"testing"

	"github.com/stretchr/testify/require"
)

func TestRuleSetSort(t *testing.T) {
	var (
		req = require.New(t)
		rr  = RuleSet{
			{Resource: ":::/*/*/*"},
			{Resource: ":::/1/2/3"},
			{Resource: ":::/1/2/*"},
			{Resource: ":::/1/*/*"},
			{Resource: ":::/1/*/3"},
			{Resource: ":::/*/*/3"},
			{Resource: ":::/*/2/*"},
		}

		c int = 0
		i     = func() int {
			c++
			return c - 1
		}
	)

	req.NotNil(rr)
	sort.Sort(rr)
	c = i()
	req.Equal(":::/1/2/3", rr[i()].Resource)
	req.Equal(":::/1/*/3", rr[i()].Resource)
	req.Equal(":::/*/*/3", rr[i()].Resource)
	req.Equal(":::/1/2/*", rr[i()].Resource)
	req.Equal(":::/*/2/*", rr[i()].Resource)
	req.Equal(":::/1/*/*", rr[i()].Resource)
	req.Equal(":::/*/*/*", rr[i()].Resource)
}

func TestRuleSet_FilterResource(t *testing.T) {
	var (
		req = require.New(t)
		rr  = RuleSet{
			{Resource: ":::/*/*/*"},
			{Resource: ":::/1/2/3"},
		}
	)

	req.Len(rr.FilterResource(NewResource(":::/1/2/3")), 1)
	req.Len(rr.FilterResource(NewResource(":::/*/*/*")), 1)
	req.Len(rr.FilterResource(NewResource(":::/*")), 0)
}

```



## Overview

This is a go file.

This file contains 54 lines of go code.

## Detailed Analysis

**Functions**: TestRuleSetSort, TestRuleSet_FilterResource

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

