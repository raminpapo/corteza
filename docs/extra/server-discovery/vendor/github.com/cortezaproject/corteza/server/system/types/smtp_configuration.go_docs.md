# smtp_configuration.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/system/types/smtp_configuration.go`
- **Size**: 488 bytes
- **Language**: go
- **Lines**: 21

## Source Code

```go
package types

type (
	SmtpConfiguration struct {
		Host          string
		Port          uint
		Recipients    []string
		Username      string
		Password      string
		TLSInsecure   bool
		TLSServerName string
	}

    // SmtpCheckResult represents the messages returned after SMTP Host validation,
    // SMTP Server configurations check and Send test email process
	SmtpCheckResult struct {
		Host   string `json:"host"`
		Server string `json:"server"`
		Send   string `json:"send"`
	}
)

```



## Overview

This is a go file.

This file contains 21 lines of go code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

