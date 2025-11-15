# Makefile

## File Metadata
- **Path**: `client/web/workflow/Makefile`
- **Size**: 1,174 bytes
- **Language**: text
- **Lines**: 42

## Source Code

```text
.PHONY: dep test build release upload


YARN_FLAGS            ?= --non-interactive --no-progress --silent --emoji false
YARN                   = yarn $(YARN_FLAGS)

REPO_NAME             ?= corteza-webapp-workflow

BUILD_FLAVOUR         ?= corteza
BUILD_FLAGS           ?= --production
BUILD_DEST_DIR         = dist
BUILD_TIME            ?= $(shell date +%FT%T%z)
BUILD_VERSION         ?= $(shell git describe --tags --abbrev=0)

BUILD_NAME             = $(REPO_NAME)-$(BUILD_VERSION)

RELEASE_NAME           = $(BUILD_NAME).tar.gz
RELEASE_EXTRA_FILES   ?= README.md LICENSE CONTRIBUTING.md DCO
RELEASE_PKEY          ?= .upload-rsa

dep:
	$(YARN) install

test:
	$(YARN) lint
	$(YARN) test:unit

build:
	export BUILD_VERSION=${BUILD_VERSION} && $(YARN) build $(BUILD_FLAGS)

release:
	@ echo $(RELEASE_NAME)
	@ cp $(RELEASE_EXTRA_FILES) $(BUILD_DEST_DIR)
	@ tar -C $(BUILD_DEST_DIR) -czf $(RELEASE_NAME) $(dir $(BUILD_DEST_DIR))

upload: $(RELEASE_PKEY)
	@ echo "put *.tar.gz" | sftp -q -o "StrictHostKeyChecking no" -i $(RELEASE_PKEY) $(RELEASE_SFTP_URI)
	@ rm -f $(RELEASE_PKEY)

$(RELEASE_PKEY):
	@ echo $(RELEASE_SFTP_KEY) | base64 -d > $(RELEASE_PKEY)
	@ chmod 0400 $@

```



## Overview

This is a text file.

This file contains 42 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

