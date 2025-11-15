# wercker.yml

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/asaskevich/govalidator/wercker.yml`
- **Size**: 238 bytes
- **Language**: yaml
- **Lines**: 15

## Source Code

```yaml
box: golang
build:
  steps:
    - setup-go-workspace

    - script:
        name: go get
        code: |
          go version
          go get -t ./...

    - script:
        name: go test
        code: |
          go test -race -v ./...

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

