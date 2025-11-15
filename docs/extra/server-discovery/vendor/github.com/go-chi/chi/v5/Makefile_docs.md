# Makefile

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/go-chi/chi/v5/Makefile`
- **Size**: 421 bytes
- **Language**: text
- **Lines**: 18

## Source Code

```text
all:
	@echo "**********************************************************"
	@echo "**                    chi build tool                    **"
	@echo "**********************************************************"


test:
	go clean -testcache && $(MAKE) test-router && $(MAKE) test-middleware

test-router:
	go test -race -v .

test-middleware:
	go test -race -v ./middleware

.PHONY: docs
docs:
	npx docsify-cli serve ./docs

```



## Overview

This is a text file.

This file contains 18 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

