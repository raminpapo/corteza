# expr_types.yaml

## File Metadata
- **Path**: `server/automation/automation/expr_types.yaml`
- **Size**: 1,157 bytes
- **Language**: yaml
- **Lines**: 19

## Source Code

```yaml
package: automation

types:
  EmailMessage:
    # using ad-hoc type for now, we'll port this to something internal
    # when email-gateway is implemented
    as: '*emailMessage'
    struct:
#      - { name: 'subject',   exprType: 'String', goType: 'string' }
#      - { name: 'addresses', exprType: 'Array',  goType: '[]*emailAddress' }
#      - { name: 'headers',   exprType: 'KVV',    goType: 'map[string][]string' }
#      - { name: 'replyTo',         exprType: 'KV',           goType: 'map[string]string',    mode: ro }
#      - { name: 'to',              exprType: 'KV',           goType: 'map[string]string',    mode: ro }
#      - { name: 'cc',              exprType: 'KV',           goType: 'map[string]string',    mode: ro }
#      - { name: 'bcc',             exprType: 'KV',           goType: 'map[string]string',    mode: ro }
#      - { name: 'parts',           exprType: 'Any',          goType: 'map[string]io.Reader', mode: ro }
#      - { name: 'embedded',        exprType: 'Any',          goType: 'map[string]io.Reader', mode: ro }
#      - { name: 'attachments',     exprType: 'Any',          goType: 'map[string]io.Reader', mode: ro }
  
```



## Overview

This is a yaml file.

This file contains 19 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

