# security.yaml

## File Metadata
- **Path**: `locale/en/corteza-server/auth/security.yaml`
- **Size**: 746 bytes
- **Language**: yaml
- **Lines**: 27

## Source Code

```yaml
template:
  title: Security

  password:
    title: Password
    change-link: Change your password

  mfa:
    title: Multi-factor authentication
    totp:
      title: Additional security with mobile app (time-based one-time-password)
      enforced: Configured and required on login
      disabled: Currently disabled
      configure: Configure
      disable: Disable

    email:
      title: Additional security with one-time-password over email
      enforced: Enabled and required on login
      disabled: Currently disabled
      enable: Configure
      disable: Disable

    all-disabled: All MFA methods are currently disabled. Ask your administrator to enable them.

alerts:
  topt-disabled: Two factor authentication with TOTP disabled

```



## Overview

This is a yaml file.

This file contains 27 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

