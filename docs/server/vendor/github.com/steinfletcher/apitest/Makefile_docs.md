# Makefile

## File Metadata
- **Path**: `server/vendor/github.com/steinfletcher/apitest/Makefile`
- **Size**: 342 bytes
- **Language**: text
- **Lines**: 13

## Source Code

```text
.PHONY: test test-examples docs fmt vet

test:
	bash -c 'diff -u <(echo -n) <(go fmt $(go list ./...))'
	go vet ./...
	go test ./... -v -covermode=atomic -coverprofile=coverage.out

test-examples:
	cd examples && go test -v ./... && \
	cd sequence-diagrams-with-sqlite-database && make test && cd ..

docs:
	cd docs && hugo server -w && cd -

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

