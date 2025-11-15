# 0001_templates.yaml

## File Metadata
- **Path**: `server/provision/701_service-solution/0001_templates.yaml`
- **Size**: 741 bytes
- **Language**: yaml
- **Lines**: 13

## Source Code

```yaml
templates:
    case_update_subject:
        type: text/plain
        template: 'Case: [{{.case.values.Number}}] {{.case.values.Subject}}'
        meta:
            short: case_update_subject
            description: case_update_subject
    case_update_content:
        type: text/html
        template: "<p>\n  Dear {{.contact.values.FirstName}},\n\n  We are contacting you with regard to the case \"{{.case.values.Subject}}\".\n  \n  {{.reason}}\n  \n  You can reply directly to this email. When replying, please make sure the ticket ID is kept in the subject so we can track your replies.\n  \n  Kind regards,\n  \n  The service team\n</p>"
        meta:
            short: case_update_content
            description: case_update_content

```



## Overview

This is a yaml file.

This file contains 13 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

