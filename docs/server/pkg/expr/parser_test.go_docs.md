# parser_test.go

## File Metadata
- **Path**: `server/pkg/expr/parser_test.go`
- **Size**: 927 bytes
- **Language**: go
- **Lines**: 52

## Source Code

```go
package expr

import (
	"context"
	"github.com/stretchr/testify/require"
	"testing"
)

func Example_simpleExpression() {
	eval(`40 + 2`, nil)
	// output:
	// 42
}

func TestParser(t *testing.T) {
	var (
		req    = require.New(t)
		ctx    = context.Background()
		p      = Parser()
		e, err = p.NewEvaluable("0 == 0")

		result bool
	)

	req.NoError(err)

	result, err = e.EvalBool(ctx, nil)
	req.NoError(err)
	req.True(result)
}

func TestGvalParser(t *testing.T) {
	var (
		req     = require.New(t)
		ctx     = context.Background()
		p       = NewGvalParser()
		vv, err = NewVars(map[string]interface{}{
			"vars":  &Vars{},
			"key":   "foo",
			"value": Must(NewString("foo")),
		})
		result interface{}
	)
	req.NoError(err)

	pp, err := p.Parse("toJSON(set(vars, key, value))")
	req.NoError(err)

	result, err = pp.Eval(ctx, vv)
	req.NoError(err)
	req.Equal("{\"foo\":{\"@value\":\"foo\",\"@type\":\"String\"}}", result)
}

```



## Overview

This is a go file.

This file contains 52 lines of go code.

## Detailed Analysis

**Functions**: Example_simpleExpression, TestParser, TestGvalParser

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

