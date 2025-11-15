# appveyor.yml

## File Metadata
- **Path**: `server/vendor/github.com/spf13/afero/appveyor.yml`
- **Size**: 320 bytes
- **Language**: yaml
- **Lines**: 15

## Source Code

```yaml
version: '{build}'
clone_folder: C:\gopath\src\github.com\spf13\afero
environment:
  GOPATH: C:\gopath
build_script:
- cmd: >-
    go version

    go env

    go get -v github.com/spf13/afero/...

    go build -v github.com/spf13/afero/...
test_script:
- cmd: go test -count=1 -cover -race -v github.com/spf13/afero/...

```



## Overview

This is a yaml file.

This file contains 15 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

