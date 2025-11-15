# command_win.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/spf13/cobra/command_win.go`
- **Size**: 452 bytes
- **Language**: go
- **Lines**: 27

## Source Code

```go
//go:build windows
// +build windows

package cobra

import (
	"fmt"
	"os"
	"time"

	"github.com/inconshreveable/mousetrap"
)

var preExecHookFn = preExecHook

func preExecHook(c *Command) {
	if MousetrapHelpText != "" && mousetrap.StartedByExplorer() {
		c.Print(MousetrapHelpText)
		if MousetrapDisplayDuration > 0 {
			time.Sleep(MousetrapDisplayDuration)
		} else {
			c.Println("Press return to continue...")
			fmt.Scanln()
		}
		os.Exit(1)
	}
}

```



## Overview

go:build windows
+build windows

This file contains 27 lines of go code.

## Detailed Analysis

**Functions**: preExecHook

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

