# healthcheck.go

## File Metadata
- **Path**: `extra/server-discovery/searcher/healthcheck.go`
- **Size**: 468 bytes
- **Language**: go
- **Lines**: 30

## Source Code

```go
package searcher

import (
	"context"
	"fmt"
	"io"
)

// Healthcheck for searcher
func Healthcheck(ctx context.Context) error {
	if DefaultEs == nil {
		return nil
	}

	esc, err := DefaultEs.Client()
	if esc == nil || err != nil {
		return fmt.Errorf("stopped")
	}

	res, err := esc.Ping(esc.Ping.WithContext(ctx))
	if err = validElasticResponse(res, err); err != nil {
		return err
	}

	defer func(Body io.ReadCloser) {
		_ = Body.Close()
	}(res.Body)

	return nil
}

```



## Overview

This is a go file.

This file contains 30 lines of go code.

## Detailed Analysis

**Functions**: Healthcheck

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

