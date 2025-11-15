# log.go

## File Metadata
- **Path**: `server/vendor/github.com/modern-go/concurrent/log.go`
- **Size**: 301 bytes
- **Language**: go
- **Lines**: 13

## Source Code

```go
package concurrent

import (
	"os"
	"log"
	"io/ioutil"
)

// ErrorLogger is used to print out error, can be set to writer other than stderr
var ErrorLogger = log.New(os.Stderr, "", 0)

// InfoLogger is used to print informational message, default to off
var InfoLogger = log.New(ioutil.Discard, "", 0)
```



## Overview

This is a go file.

This file contains 13 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

