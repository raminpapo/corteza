# healthcheck.go

## File Metadata
- **Path**: `server/pkg/corredor/healthcheck.go`
- **Size**: 580 bytes
- **Language**: go
- **Lines**: 34

## Source Code

```go
package corredor

import (
	"context"
	"fmt"

	"google.golang.org/grpc/connectivity"
)

// Healtcheck for global
func Healthcheck(_ context.Context) error {
	svc := Service()

	if svc == nil {
		return fmt.Errorf("uninitialized")
	}

	if !svc.opt.Enabled {
		return nil
	}

	if svc.conn == nil {
		// working around edge-case where health-check is called
		// but conn variable is not set;
		// prevents nil pointer dereference error
		return nil
	}

	if state := svc.conn.GetState(); state != connectivity.Ready {
		return fmt.Errorf("connection is %s", state)
	}

	return nil
}

```



## Overview

This is a go file.

This file contains 34 lines of go code.

## Detailed Analysis

**Functions**: Healthcheck

## Related Files

- Test: [healthcheck_test.go](./healthcheck_test.go_docs.md)

## Usage & Examples

No usage examples found in source.

