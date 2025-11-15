# json_reader.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/elastic/go-elasticsearch/v7/esutil/json_reader.go`
- **Size**: 1,611 bytes
- **Language**: go
- **Lines**: 82

## Source Code

```go
// Licensed to Elasticsearch B.V. under one or more agreements.
// Elasticsearch B.V. licenses this file to you under the Apache 2.0 License.
// See the LICENSE file in the project root for more information.

package esutil

import (
	"bytes"
	"encoding/json"
	"io"
)

// NewJSONReader encodes v into JSON and returns it as an io.Reader.
//
func NewJSONReader(v interface{}) io.Reader {
	return &JSONReader{val: v, buf: nil}
}

// JSONEncoder defines the interface for custom JSON encoders.
//
type JSONEncoder interface {
	EncodeJSON(io.Writer) error
}

// JSONReader represents a reader which takes an interface value,
// encodes it into JSON, and wraps it in an io.Reader.
//
type JSONReader struct {
	val interface{}
	buf interface {
		io.ReadWriter
		io.WriterTo
	}
}

// Read implements the io.Reader interface.
//
func (r *JSONReader) Read(p []byte) (int, error) {
	if r.buf == nil {
		r.buf = new(bytes.Buffer)
		if err := r.encode(r.buf); err != nil {
			return 0, err
		}
	}

	return r.buf.Read(p)
}

// WriteTo implements the io.WriterTo interface.
//
func (r *JSONReader) WriteTo(w io.Writer) (int64, error) {
	cw := countingWriter{Writer: w}
	err := r.encode(&cw)
	return int64(cw.n), err
}

func (r *JSONReader) encode(w io.Writer) error {
	var err error

	if e, ok := r.val.(JSONEncoder); ok {
		err = e.EncodeJSON(w)
		if err != nil {
			return err
		}
		return nil
	}

	return json.NewEncoder(w).Encode(r.val)
}

type countingWriter struct {
	io.Writer
	n int
}

func (cw *countingWriter) Write(p []byte) (int, error) {
	n, err := cw.Writer.Write(p)
	if n > 0 {
		cw.n += n
	}
	return n, err
}

```



## Overview

Licensed to Elasticsearch B.V. under one or more agreements.
Elasticsearch B.V. licenses this file to you under the Apache 2.0 License.
See the LICENSE file in the project root for more information.

This file contains 82 lines of go code.

## Detailed Analysis

**Types**: JSONEncoder, JSONReader, countingWriter

**Functions**: NewJSONReader, Read, WriteTo, encode, Write

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

