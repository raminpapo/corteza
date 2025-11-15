# configurator.yaml

## File Metadata
- **Path**: `locale/en/corteza-webapp-workflow/configurator.yaml`
- **Size**: 749 bytes
- **Language**: yaml
- **Lines**: 23

## Source Code

```yaml
configuration: Configuration
edge: Edge
name:
  label: Name *
  placeholder: Workflow name
handle:
  label: Handle
  placeholder: handle (a - z, 0 - 9, underscore, dash)
  invalid-handle-characters: Should be at least 2 characters long. Can contain only letters, numbers, underscores and dots. Must end with letter or number
description:
  label: Description
  placeholder: Describe what this workflow does
target: Target
tooltip:
  run-workflow: Run workflow
  configure-step: Configure step
run-as:
  label: Run as
  placeholder: User that will execute the workflow
  description: When not explicitly set, workflow will be executed by user that invoked it
sub-workflow:
  label: Subworkflow
  description: Subworkflows can't have enabled triggers

```



## Overview

This is a yaml file.

This file contains 23 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

