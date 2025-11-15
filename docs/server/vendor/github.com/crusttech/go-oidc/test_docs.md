# test

## File Metadata
- **Path**: `server/vendor/github.com/crusttech/go-oidc/test`
- **Size**: 463 bytes
- **Language**: text
- **Lines**: 16

## Source Code

```text
#!/bin/bash

set -e

# Filter out any files with a !golint build tag.
LINTABLE=$( go list -tags=golint -f '
  {{- range $i, $file := .GoFiles -}}
    {{ $file }} {{ end }}
  {{ range $i, $file := .TestGoFiles -}}
    {{ $file }} {{ end }}' github.com/coreos/go-oidc )

go test -v -i -race github.com/coreos/go-oidc/...
go test -v -race github.com/coreos/go-oidc/...
golint -set_exit_status $LINTABLE
go vet github.com/coreos/go-oidc/...
go build -v ./example/...

```



## Overview

!/bin/bash

This file contains 16 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

