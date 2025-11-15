# 2000_access_control.yaml

## File Metadata
- **Path**: `server/provision/400_discovery/2000_access_control.yaml`
- **Size**: 501 bytes
- **Language**: yaml
- **Lines**: 24

## Source Code

```yaml
deny:
  indexer_private:
    corteza::system/:
      - applications.search
      - auth-clients.search
      - users.search
      - templates.search
      - roles.search

  indexer_protected:
    corteza::system/:
      - applications.search
      - auth-clients.search
      - users.search
      - templates.search
      - roles.search

  indexer_public:
    corteza::system/:
      - applications.search
      - auth-clients.search
      - users.search
      - templates.search
      - roles.search

```



## Overview

This is a yaml file.

This file contains 24 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

