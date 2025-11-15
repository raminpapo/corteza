# appveyor.yml

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/sprig/appveyor.yml`
- **Size**: 372 bytes
- **Language**: yaml
- **Lines**: 26

## Source Code

```yaml

version: build-{build}.{branch}

clone_folder: C:\gopath\src\github.com\Masterminds\sprig
shallow_clone: true

environment:
  GOPATH: C:\gopath

platform:
  - x64

install:
  - go get -u github.com/Masterminds/glide
  - set PATH=%GOPATH%\bin;%PATH%
  - go version
  - go env

build_script:
  - glide install
  - go install ./...

test_script:
  - go test -v

deploy: off

```



## Overview

This is a yaml file.

This file contains 26 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

