# env.go

## File Metadata
- **Path**: `server/tests/helpers/env.go`
- **Size**: 312 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package helpers

import (
	"github.com/joho/godotenv"
	"os"
)

// RecursiveDotEnvLoad loads ENV variables from .evn files 3 levels down
func RecursiveDotEnvLoad() {
	for _, loc := range []string{".env", "../.env", "../../.env"} {
		if _, err := os.Stat(loc); err == nil {
			godotenv.Load(loc)
			break
		}
	}
}

```



## Overview

This is a go file.

This file contains 16 lines of go code.

## Detailed Analysis

**Functions**: RecursiveDotEnvLoad

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

