# appveyor.yml

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/goutils/appveyor.yml`
- **Size**: 255 bytes
- **Language**: yaml
- **Lines**: 21

## Source Code

```yaml
version: build-{build}.{branch}

clone_folder: C:\gopath\src\github.com\Masterminds\goutils
shallow_clone: true

environment:
  GOPATH: C:\gopath

platform:
  - x64

build: off

install:
  - go version
  - go env

test_script:
  - go test -v

deploy: off

```



## Overview

This is a yaml file.

This file contains 21 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

