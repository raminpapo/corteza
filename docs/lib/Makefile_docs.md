# Makefile

## File Metadata
- **Path**: `lib/Makefile`
- **Size**: 560 bytes
- **Language**: text
- **Lines**: 15

## Source Code

```text
.PHONY: build dev

build:
	@echo "---Building js---"
	@(cd $(CURDIR)/js && yarn && yarn build) || (echo "Failed to build js"; exit 1)
	@echo "---Building vue---"
	@(cd $(CURDIR)/vue && yarn && yarn build) || (echo "Failed to build vue"; exit 1)

dev: build
	@echo "---Creating sym link for js---"
	@(cd $(CURDIR)/js && yarn link) || (echo "Failed to link js"; exit 1)
	@echo "---Building vue and creating sym link---"
	@(cd $(CURDIR)/vue && yarn link && yarn link @cortezaproject/corteza-js) || (echo "Failed to process vue lib"; exit 1)

.DEFAULT_GOAL := dev

```



## Overview

This is a text file.

This file contains 15 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

