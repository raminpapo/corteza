# auth.yaml

## File Metadata
- **Path**: `server/provision/001_settings/auth.yaml`
- **Size**: 498 bytes
- **Language**: yaml
- **Lines**: 15

## Source Code

```yaml
settings:
  auth.external.enabled: true
  auth.mail.from-address: info@example.tld
  auth.mail.from-name: Corteza
  auth.internal.enabled: true
  auth.internal.signup.enabled: true
  auth.internal.profile-avatar.enabled: true

  # We add this through provision procedures
  # if we detect valid SMTP settings
  # auth.internal.signup.email-confirmation-required: true

  # We add this through provision procedures
  # if we detect valid SMTP settings
  # auth.internal.password-reset.enabled: true

```



## Overview

This is a yaml file.

This file contains 15 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

