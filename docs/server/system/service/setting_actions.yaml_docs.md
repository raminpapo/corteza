# setting_actions.yaml

## File Metadata
- **Path**: `server/system/service/setting_actions.yaml`
- **Size**: 1,514 bytes
- **Language**: yaml
- **Lines**: 52

## Source Code

```yaml
# List of loggable service actions

resource: system:setting
service: settings

# Default sensitivity for actions
defaultActionSeverity: notice

# default severity for errors
defaultErrorSeverity: alert

import:
  - github.com/cortezaproject/corteza/server/system/types

props:
  - name: settings
    type: "*types.SettingValue"
    fields: [ name, value ]

actions:
  - action: lookup
    log: "looked-up for a setting"
    severity: info

errors:
  - error: notAllowedToRead
    message: "not allowed to read this setting"
    log: "failed to read {{settings.name}}; insufficient permissions"

  - error: notAllowedToManage
    message: "not allowed to manage this setting"
    log: "failed to manage {{settings.name}}; insufficient permissions"

  - error: invalidPasswordMinLength
    message: "password constraint minimum length should be at least 8 characters"
    severity: warning

  - error: invalidPasswordMinUpperCase
    message: "password constraint minimum upper case count should not be a negative number"
    severity: warning

  - error: invalidPasswordMinLowerCase
    message: "password constraint minimum lower case count should not be a negative number"
    severity: warning

  - error: invalidPasswordMinNumCount
    message: "password constraint minimum number count should not be a negative number"
    severity: warning

  - error: invalidPasswordMinSpecialCharCount
    message: "password constraint minimum special character count should not be a negative number"
    severity: warning

```



## Overview

List of loggable service actions

This file contains 52 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

