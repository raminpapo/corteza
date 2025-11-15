# util.go

## File Metadata
- **Path**: `server/pkg/objstore/util.go`
- **Size**: 1,023 bytes
- **Language**: go
- **Lines**: 53

## Source Code

```go
package objstore

import (
	"fmt"
	"github.com/pkg/errors"
	"io"
	"mime/multipart"
	"net/url"

	"github.com/cortezaproject/corteza/server/pkg/http"
)

func FromURL(fileURL string) (io.ReadCloser, error) {
	if u, err := url.ParseRequestURI(fileURL); err != nil {
		return nil, errors.WithStack(err)
	} else if u.Scheme != "https" {
		return nil, fmt.Errorf("Only HTTPS is supported for file uploads")
	}

	client, err := http.New(&http.Config{
		Timeout: 10,
	})

	if err != nil {
		return nil, errors.WithStack(err)
	}

	req, err := client.Get(fileURL)
	if err != nil {
		return nil, err
	}

	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	return resp.Body, nil
}

func FromMultipartFile(file *multipart.FileHeader) (io.ReadCloser, error) {
	reader, err := file.Open()
	if err != nil {
		return nil, errors.WithStack(err)
	}
	return reader, nil
}

func FromAny(file *multipart.FileHeader, url string) (io.ReadCloser, error) {
	if file != nil {
		return FromMultipartFile(file)
	}
	return FromURL(url)
}

```



## Overview

This is a go file.

This file contains 53 lines of go code.

## Detailed Analysis

**Functions**: FromURL, FromMultipartFile, FromAny

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

