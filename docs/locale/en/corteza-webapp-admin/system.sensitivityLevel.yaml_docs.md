# system.sensitivityLevel.yaml

## File Metadata
- **Path**: `locale/en/corteza-webapp-admin/system.sensitivityLevel.yaml`
- **Size**: 1,078 bytes
- **Language**: yaml
- **Lines**: 45

## Source Code

```yaml
editor:
  new: New Sensitivity Level
  title:
    create: Create sensitivity level
    edit: Edit sensitivity level
  info:
    title: Basic Information
    handle:
      label: Handle
      placeholder: handle (a - z, 0 - 9, underscore, dash)
      invalid-characters: Should be at least 2 characters long. Can contain only letters, numbers, underscores and dots. Must end with letter or number
    name: Name *
    description: Description
    level: Level {{level}}
    createdAt: Created at
    createdBy: Created by
    delete: Delete
    deletedAt: Deleted at
    undelete: Undelete
    updatedAt: Updated at

list:
  title: Sensitivity Levels
  loading: Loading sensitivity levels
  new: New Sensitivity Level
  columns:
    actions: ''
    'meta.name': Name
    level: Level
    createdAt: Created
    state: State
  delete: Delete
  undelete: Undelete
  rows:
    filters:
      deleted: Deleted
  filterForm:
    deleted:
      label: deleted sensitivity levels
    excluded:
      label: Without
    exclusive:
      label: Only
    inclusive:
      label: Including

```



## Overview

This is a yaml file.

This file contains 45 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

