# expr_types_test.go

## File Metadata
- **Path**: `server/system/automation/expr_types_test.go`
- **Size**: 930 bytes
- **Language**: go
- **Lines**: 40

## Source Code

```go
package automation

import (
	"context"
	"github.com/cortezaproject/corteza/server/pkg/expr"
	"github.com/cortezaproject/corteza/server/system/types"
	"github.com/stretchr/testify/require"
	"testing"
)

func TestUser(t *testing.T) {
	var (
		req    = require.New(t)
		u, err = NewUser(&types.User{Handle: "handle"})
	)

	req.NoError(err)
	req.Equal("handle", u.value.Handle)
	req.Error(u.AssignFieldValue("some-unexisting-field", nil))
	req.NoError(u.AssignFieldValue("email", expr.Must(expr.NewString("dummy@domain.tpl"))))
	req.Equal("dummy@domain.tpl", u.value.Email)
}

func TestUser_Expr(t *testing.T) {
	var (
		req   = require.New(t)
		u, _  = NewUser(&types.User{Handle: "hendl"})
		scope = &expr.Vars{}
	)

	req.NoError(scope.Set("user", u))

	eval, err := expr.NewParser().Parse("user.handle")
	req.NoError(err)

	res, err := eval.Eval(context.Background(), scope)
	req.NoError(err)

	req.Equal("hendl", res.(string))
}

```



## Overview

This is a go file.

This file contains 40 lines of go code.

## Detailed Analysis

**Functions**: TestUser, TestUser_Expr

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

