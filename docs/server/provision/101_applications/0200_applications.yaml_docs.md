# 0200_applications.yaml

## File Metadata
- **Path**: `server/provision/101_applications/0200_applications.yaml`
- **Size**: 1,779 bytes
- **Language**: yaml
- **Lines**: 72

## Source Code

```yaml
applications:
  - name: Namespaces
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/low-code-platform.png
      logo: applications/low-code-platform.png
      url: compose/

  - name: CRM Suite
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/low-code-crm-app.png
      logo: applications/low-code-crm-app.png
      url: compose/ns/crm/pages

  - name: Case Management
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/low-code-service-solution-app.png
      logo: applications/low-code-service-solution-app.png
      url: compose/ns/service-solution/pages

  - name: Jitsi Video Conferencing
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/video-conference.png
      logo: applications/video-conference.png
      url: bridge/jitsi/

  - name: Admin Area
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/admin-area.png
      logo: applications/admin-area.png
      url: admin/

  - name: Workflows
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/workflows.png
      logo: applications/workflows.png
      url: workflow/

  - name: Reporter
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/reporter.png
      logo: applications/reporter.png
      url: reporter/

  - name: Privacy
    (envoy): { skipIf: "!missing" }
    enabled: true
    unify:
      listed: true
      icon: applications/privacy.png
      logo: applications/privacy.png
      url: privacy/

```



## Overview

This is a yaml file.

This file contains 72 lines of yaml code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

