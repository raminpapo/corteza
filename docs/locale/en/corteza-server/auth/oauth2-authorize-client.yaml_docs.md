# oauth2-authorize-client.yaml

## File Metadata
- **Path**: `locale/en/corteza-server/auth/oauth2-authorize-client.yaml`
- **Size**: 571 bytes
- **Language**: yaml
- **Lines**: 14

## Source Code

```yaml
template:
  title: Authorize
  form:
    greeting-paragraph: Hello
    question-for-client: would like to perform actions on this Corteza server on your behalf.
    buttons:
      allow: Allow
      deny: Deny
  links:
    mistake: If this is a mistake, please <a data-test-id="link-logout" href="{{link}}">log out</a>.
  errors:
    invalid-user: Cannot continue with unauthorized email, visit <a data-test-id="link-redirect-to-profile" href="{{link}}">your profile</a> and resolve the issue.
alerts:
  denied: 'Failed to authorize {{client}}: insufficient permissions'

```



## Overview

This is a yaml file.

This file contains 14 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

