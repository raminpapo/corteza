# healthcheck.yml

## File Metadata
- **Path**: `server/provision/002_templates/healthcheck.yml`
- **Size**: 537 bytes
- **Language**: yaml
- **Lines**: 17

## Source Code

```yaml
templates:
  smtp_configuration_check_subject:
    type: text/plain
    meta:
      short: SMTP configuration check content
    template: SMTP connection check

  smtp_configuration_check_content:
    type: text/html
    meta:
      short: SMTP configuration check content
    template: |-
      {{template "email_general_header" .}}
        <h2 style="color: #568ba2;text-align: center;">SMTP configurations check</h2>
        <p>Hello,</p>
        <p>Your SMTP configuration test passed</p>
      {{template "email_general_footer" .}}

```



## Overview

This is a yaml file.

This file contains 17 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

