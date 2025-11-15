# mailproc_test.go

## File Metadata
- **Path**: `server/system/types/mailproc_test.go`
- **Size**: 1,496 bytes
- **Language**: go
- **Lines**: 59

## Source Code

```go
package types

import (
	"net/mail"
	"reflect"
	"strings"
	"testing"
	"time"
)

func Test_mailProcMessage(t *testing.T) {
	tests := []struct {
		name    string
		input   string
		wantOut *MailMessage
		wantErr bool
	}{
		{name: "basics",
			input: `
From: <sender@testing.cortezaproject.org>
To: <rcpt@testing.cortezaproject.org>
Subject: Customer service contact info
Message-ID: <1234@local.machine.example>

Ola Corteza!
`,
			wantOut: &MailMessage{
				Date:    time.Time{},
				Subject: "Customer service contact info",
				Header: MailMessageHeader{
					From: []*mail.Address{{Address: "sender@testing.cortezaproject.org"}},
					To:   []*mail.Address{{Address: "rcpt@testing.cortezaproject.org"}},

					Raw: map[string][]string{
						"From":       []string{"<sender@testing.cortezaproject.org>"},
						"To":         []string{"<rcpt@testing.cortezaproject.org>"},
						"Subject":    []string{"Customer service contact info"},
						"Message-Id": []string{"<1234@local.machine.example>"},
					},
				},
				RawBody: []byte(`Ola Corteza!`),
			}},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			input := strings.NewReader(strings.TrimSpace(tt.input))
			gotOut, err := NewMailMessage(input)

			if (err != nil) != tt.wantErr {
				t.Errorf("mailProcMessage() error = %v, wantErr %v", err, tt.wantErr)
				return
			}
			if !reflect.DeepEqual(gotOut, tt.wantOut) {
				t.Errorf("mailProcMessage() \ngotOut: %v, \n  want: %v", gotOut, tt.wantOut)
			}
		})
	}
}

```



## Overview

This is a go file.

This file contains 59 lines of go code.

## Detailed Analysis

**Functions**: Test_mailProcMessage

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

