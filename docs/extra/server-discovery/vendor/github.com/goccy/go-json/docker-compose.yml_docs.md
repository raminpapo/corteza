# docker-compose.yml

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/goccy/go-json/docker-compose.yml`
- **Size**: 260 bytes
- **Language**: yaml
- **Lines**: 13

## Source Code

```yaml
version: '2'
services:
  go-json:
    image: golang:1.18
    volumes:
      - '.:/go/src/go-json'
    deploy:
      resources:
        limits:
          memory: 620M
    working_dir: /go/src/go-json
    command: |
      sh -c "go test -c . && ls go-json.test"

```



## Overview

This is a yaml file.

This file contains 13 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

