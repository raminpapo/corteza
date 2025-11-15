# notification.go

## File Metadata
- **Path**: `server/compose/rest/notification.go`
- **Size**: 1,360 bytes
- **Language**: go
- **Lines**: 62

## Source Code

```go
package rest

import (
	"context"
	"fmt"

	"github.com/cortezaproject/corteza/server/compose/rest/request"
	"github.com/cortezaproject/corteza/server/compose/service"
	"github.com/cortezaproject/corteza/server/compose/types"
)

type (
	Notification struct {
		svc notificationService
	}

	contentPayload struct {
		Plain string `json:"plain"`
		HTML  string `json:"html"`
	}

	notificationService interface {
		SendEmail(context.Context, *types.EmailNotification) error
	}
)

func (Notification) New() *Notification {
	return &Notification{
		svc: service.DefaultNotification,
	}
}

// EmailSend assembles Email Message and pushes message to notification service
func (ctrl *Notification) EmailSend(ctx context.Context, r *request.NotificationEmailSend) (interface{}, error) {
	ntf := &types.EmailNotification{
		To:                r.To,
		Cc:                r.Cc,
		ReplyTo:           r.ReplyTo,
		Subject:           r.Subject,
		RemoteAttachments: r.RemoteAttachments,
	}

	var cp = contentPayload{}
	if err := r.Content.Unmarshal(&cp); err != nil {
		return false, fmt.Errorf("could not unmarshal content: %w", err)
	} else {
		if len(cp.HTML) > 0 {
			ntf.ContentHTML = cp.HTML

		}

		if len(cp.Plain) > 0 {
			ntf.ContentPlain = cp.Plain
		}
	}

	if err := ctrl.svc.SendEmail(ctx, ntf); err != nil {
		return false, err
	} else {
		return true, nil
	}
}

```



## Overview

This is a go file.

This file contains 62 lines of go code.

## Detailed Analysis

**Functions**: New, EmailSend

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

