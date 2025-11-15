# smtp_configuration_checker.go

## File Metadata
- **Path**: `server/system/rest/smtp_configuration_checker.go`
- **Size**: 1,154 bytes
- **Language**: go
- **Lines**: 47

## Source Code

```go
package rest

import (
	"context"
	"github.com/cortezaproject/corteza/server/system/rest/request"
	"github.com/cortezaproject/corteza/server/system/service"
	"github.com/cortezaproject/corteza/server/system/types"
)

type (
	SmtpConfigurationChecker struct {
		svc smtpConfigurationCheckerService
	}

	smtpConfigurationCheckerService interface {
		Check(context.Context, *types.SmtpConfiguration) (*types.SmtpCheckResult, error)
	}
)

func (SmtpConfigurationChecker) New() *SmtpConfigurationChecker {
	return &SmtpConfigurationChecker{
		svc: service.DefaultSMTPChecker,
	}
}

func (ctrl *SmtpConfigurationChecker) Check(ctx context.Context, r *request.SmtpConfigurationCheckerCheck) (interface{}, error) {
	var (
		err          error
		checkResults = &types.SmtpCheckResult{}
		smtp         = &types.SmtpConfiguration{
			Host:          r.Host,
			Port:          r.Port,
			Recipients:    r.Recipients,
			Username:      r.Username,
			Password:      r.Password,
			TLSInsecure:   r.TlsInsecure,
			TLSServerName: r.TlsServerName,
		}
	)

	checkResults, err = ctrl.svc.Check(ctx, smtp)
	if err != nil {
		return nil, err
	}

	return checkResults, nil
}

```



## Overview

This is a go file.

This file contains 47 lines of go code.

## Detailed Analysis

**Functions**: New, Check

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

