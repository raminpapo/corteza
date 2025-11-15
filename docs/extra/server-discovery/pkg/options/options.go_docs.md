# options.go

## File Metadata
- **Path**: `extra/server-discovery/pkg/options/options.go`
- **Size**: 733 bytes
- **Language**: go
- **Lines**: 47

## Source Code

```go
package options

type (
	Options struct {
		Corteza     CortezaOpt
		ES          EsOpt
		Indexer     IndexerOpt
		Searcher    SearcherOpt
		Environment EnvironmentOpt
		HTTPServer  HttpServerOpt
		WaitFor     WaitForOpt
	}
)

// @todo: add codegen for options

func Init() (opt *Options, err error) {
	indexer, err := Indexer()
	if err != nil {
		return
	}

	searcher, err := Searcher()
	if err != nil {
		return
	}

	es, err := ES()
	if err != nil {
		return
	}

	corteza, err := Corteza()
	if err != nil {
		return
	}

	return &Options{
		Corteza:     *corteza,
		ES:          *es,
		Indexer:     *indexer,
		Searcher:    *searcher,
		Environment: *Environment(),
		HTTPServer:  *HttpServer(),
		WaitFor:     *WaitFor(),
	}, nil
}

```



## Overview

This is a go file.

This file contains 47 lines of go code.

## Detailed Analysis

**Functions**: Init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

