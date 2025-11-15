# util.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/ql/util.go`
- **Size**: 1,067 bytes
- **Language**: go
- **Lines**: 56

## Source Code

```go
package ql

import (
	"regexp"
	"strings"
)

var (
	truthy = regexp.MustCompile(`^(t(rue)?|y(es)?|1)$`)
)

// Check what boolean value the given string conforms to
func evalBool(v string) bool {
	return truthy.MatchString(strings.ToLower(v))
}

// Check if the given string is a float
func isFloaty(v string) bool {
	return strings.Contains(v, ".")
}

func MergeAnd(a, b *ASTNode) *ASTNode {
	return merger(a, b, "and")
}

func MergeOr(a, b *ASTNode) *ASTNode {
	return merger(a, b, "or")
}

func merger(a, b *ASTNode, ref string) *ASTNode {
	// 1. merge the two
	aa := make(ASTNodeSet, 0, 2)

	// It needs to be under a group, so we get an `(a) and/or (b)`
	if a != nil {
		aa = append(aa, &ASTNode{Ref: "group", Args: ASTNodeSet{a}})
	}
	if b != nil {
		aa = append(aa, &ASTNode{Ref: "group", Args: ASTNodeSet{b}})
	}

	// 2. flatten
	// @todo do some more in-depth processing?
	if len(aa) == 1 {
		// this [0][0] will always hold if we get to this point
		return aa[0].Args[0]
	}
	if len(aa) == 0 {
		return nil
	}

	return &ASTNode{
		Ref:  ref,
		Args: aa,
	}
}

```



## Overview

This is a go file.

This file contains 56 lines of go code.

## Detailed Analysis

**Functions**: evalBool, isFloaty, MergeAnd, MergeOr, merger

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

