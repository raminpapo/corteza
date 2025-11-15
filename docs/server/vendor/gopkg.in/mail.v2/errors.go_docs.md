# errors.go

## File Metadata
- **Path**: `server/vendor/gopkg.in/mail.v2/errors.go`
- **Size**: 407 bytes
- **Language**: go
- **Lines**: 16

## Source Code

```go
package mail

import "fmt"

// A SendError represents the failure to transmit a Message, detailing the cause
// of the failure and index of the Message within a batch.
type SendError struct {
	// Index specifies the index of the Message within a batch.
	Index uint
	Cause error
}

func (err *SendError) Error() string {
	return fmt.Sprintf("gomail: could not send email %d: %v",
		err.Index+1, err.Cause)
}

```



## Overview

A SendError represents the failure to transmit a Message, detailing the cause
of the failure and index of the Message within a batch.

This file contains 16 lines of go code.

## Detailed Analysis

**Types**: SendError

**Functions**: Error

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

