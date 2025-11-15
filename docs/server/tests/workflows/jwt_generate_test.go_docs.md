# jwt_generate_test.go

## File Metadata
- **Path**: `server/tests/workflows/jwt_generate_test.go`
- **Size**: 635 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package workflows

import (
	"context"
	_ "embed"
	"strings"
	"testing"

	"github.com/cortezaproject/corteza/server/automation/types"
	"github.com/stretchr/testify/require"
)

//go:embed testdata/jwt_generate/match_token
var tkn string

func Test_jwt_generate(t *testing.T) {
	var (
		ctx = bypassRBAC(context.Background())
		req = require.New(t)

		aux = struct {
			Token string
		}{}
	)

	req.NoError(defStore.TruncateAttachments(ctx))

	loadNewScenario(ctx, t)

	vars, _ := mustExecWorkflow(ctx, t, "jwt_generate", types.WorkflowExecParams{})

	req.NoError(vars.Decode(&aux))
	req.Equal(strings.TrimSuffix(tkn, "\n"), aux.Token)
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: Test_jwt_generate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

