# Makefile

## File Metadata
- **Path**: `server/vendor/github.com/Masterminds/sprig/Makefile`
- **Size**: 175 bytes
- **Language**: text
- **Lines**: 13

## Source Code

```text

HAS_GLIDE := $(shell command -v glide;)

.PHONY: test
test:
	go test -v .

.PHONY: setup
setup:
ifndef HAS_GLIDE
	go get -u github.com/Masterminds/glide
endif
	glide install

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

