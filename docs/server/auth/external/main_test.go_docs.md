# main_test.go

## File Metadata
- **Path**: `server/auth/external/main_test.go`
- **Size**: 198 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package external

import (
	"os"
	"testing"

	"github.com/cortezaproject/corteza/server/pkg/logger"
)

func TestMain(m *testing.M) {
	logger.SetDefault(logger.MakeDebugLogger())
	os.Exit(m.Run())
}

```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

**Functions**: TestMain

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

