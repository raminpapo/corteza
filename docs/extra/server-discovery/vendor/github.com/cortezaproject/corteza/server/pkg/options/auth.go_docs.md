# auth.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/auth.go`
- **Size**: 412 bytes
- **Language**: go
- **Lines**: 17

## Source Code

```go
package options

import (
	"crypto/md5"
	"fmt"
)

func getSecretFromEnv(salt string) string {
	gen := salt
	// generate default secrets from virtualhost/hostname and DB_DSN value.
	// this will keep the secret the same through restarts
	gen += EnvString("DB_DSN", "memory")
	// pick one of the env that holds hostname
	gen += EnvString("HOSTNAME", "localhost")

	return fmt.Sprintf("%x", md5.Sum([]byte(gen)))
}

```



## Overview

This is a go file.

This file contains 17 lines of go code.

## Detailed Analysis

**Functions**: getSecretFromEnv

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

