# service_test.go

## File Metadata
- **Path**: `server/pkg/locale/service_test.go`
- **Size**: 579 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package locale

import (
	"testing"

	"github.com/cortezaproject/corteza/server/pkg/options"
	"github.com/stretchr/testify/require"
	"go.uber.org/zap"
	"golang.org/x/text/language"
)

// tested with
// go test -count 10 -race -run TestServiceReloadAndTranslate ./pkg/locale/...
func TestServiceReloadAndTranslate(t *testing.T) {
	var (
		req      = require.New(t)
		svc, err = Service(zap.NewNop(), options.LocaleOpt{
			Languages: "en",
		})

		tag = language.English
	)

	req.NoError(err)
	req.NotNil(svc)
	go svc.ResourceTranslations(tag, "resource")
	go svc.ReloadStatic()
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: TestServiceReloadAndTranslate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

