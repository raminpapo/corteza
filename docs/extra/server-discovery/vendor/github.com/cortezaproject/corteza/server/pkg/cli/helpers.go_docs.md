# helpers.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/cli/helpers.go`
- **Size**: 388 bytes
- **Language**: go
- **Lines**: 28

## Source Code

```go
package cli

import (
	"errors"
	"fmt"
	"os"
)

func HandleError(err error) {
	if err = unwrapGeneric(err); err == nil {
		return
	}

	_, _ = fmt.Fprintln(os.Stderr, err.Error())
	os.Exit(1)
}

func unwrapGeneric(err error) error {
	for {
		g, ok := err.(interface{ IsGeneric() bool })
		if ok && g != nil && g.IsGeneric() {
			err = errors.Unwrap(err)
			continue
		}

		return err
	}
}

```



## Overview

This is a go file.

This file contains 28 lines of go code.

## Detailed Analysis

**Functions**: HandleError, unwrapGeneric

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

