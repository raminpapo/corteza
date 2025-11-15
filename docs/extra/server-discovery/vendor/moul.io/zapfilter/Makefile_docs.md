# Makefile

## File Metadata
- **Path**: `extra/server-discovery/vendor/moul.io/zapfilter/Makefile`
- **Size**: 247 bytes
- **Language**: text
- **Lines**: 13

## Source Code

```text
GOPKG ?=	moul.io/zapfilter
DOCKER_IMAGE ?=	moul/zapfilter
GOBINS ?=	.
NPM_PACKAGES ?=	.

include rules.mk

generate:
	GO111MODULE=off go get github.com/campoy/embedmd
	mkdir -p .tmp
	go doc -all > .tmp/godoc.txt
	embedmd -w README.md
	rm -rf .tmp

```



## Overview

This is a text file.

This file contains 13 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

