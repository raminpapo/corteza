# request_test.go

## File Metadata
- **Path**: `server/pkg/http/request_test.go`
- **Size**: 1,283 bytes
- **Language**: go
- **Lines**: 43

## Source Code

```go
package http

import (
	"io"
	h "net/http"
	"strings"
	"testing"

	"github.com/stretchr/testify/require"
)

func Test_requestReadMultiple(t *testing.T) {
	var (
		req = require.New(t)
		tt  = `Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi placerat suscipit finibus. Morbi luctus et lorem sed euismod. Donec bibendum lorem non justo pretium, a sagittis augue mollis. In varius libero id purus convallis pretium. Vestibulum ac mauris aliquet, pulvinar massa eu, rhoncus ipsum. Cras sit amet euismod metus, in tincidunt sapien. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Sed scelerisque vulputate imperdiet. Nulla orci magna, fringilla sit amet tempor vel, tempus pulvinar urna.`
	)

	r, _ := h.NewRequest("POST", "/foo", strings.NewReader(tt))
	rs, err := NewRequest(r)

	req.NoError(err)
	req.Equal(tt, must(io.ReadAll(rs.Body)))
	req.Equal(tt, must(io.ReadAll(rs.Body)))
}

func Test_requestReadMultipleNoBody(t *testing.T) {
	var req = require.New(t)
	r, _ := h.NewRequest("POST", "/foo", h.NoBody)

	rs, err := NewRequest(r)

	req.NoError(err)
	req.Equal(``, must(io.ReadAll(rs.Body)))
	req.Equal(``, must(io.ReadAll(rs.Body)))
}

func must(b []byte, e error) string {
	if e != nil {
		panic(e)
	}

	return string(b)
}

```



## Overview

This is a go file.

This file contains 43 lines of go code.

## Detailed Analysis

**Functions**: Test_requestReadMultiple, Test_requestReadMultipleNoBody, must

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

